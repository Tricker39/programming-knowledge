# 从零开始开发一个基于 Vue3 的开发模板（六）

## 集成 `axios`

安装命令

```bash:no-line-numbers
pnpm add axios
```

在根目录下创建 `utils` 文件夹，在该文件夹下创建 `request.ts` 文件用来封装 `axios`

```typescript
/**
 * axios 请求封装：
 * - 统一的 baseURL、默认超时、响应解包与错误归一化
 * - 通过 cancelable 参数按需开启取消能力（默认不可取消），支持按标识取消与批量取消
 * - 通过 createRequest 可创建相互独立、拥有各自取消池的实例
 */
import axios, {
  type AxiosError,
  type AxiosInstance,
  type AxiosRequestConfig,
  type AxiosResponse,
  type GenericAbortSignal,
  type InternalAxiosRequestConfig,
} from 'axios'

/** 默认请求超时时间（毫秒），可通过 timeout 覆盖，设为 0 表示不超时 */
export const DEFAULT_TIMEOUT = 10000

/** 归一化后的错误类型：取消、超时、HTTP 错误、网络异常、其他未知错误 */
export type RequestErrorCode =
  | 'CANCELED'
  | 'TIMEOUT'
  | 'HTTP_ERROR'
  | 'NETWORK_ERROR'
  | 'UNKNOWN_ERROR'

/** 请求配置：在 axios 原生配置上扩展取消相关参数 */
export interface RequestConfig<D = unknown> extends AxiosRequestConfig<D> {
  /** 是否允许取消该请求，默认 false（不可取消） */
  cancelable?: boolean
  /** 自定义取消标识，需配合 cancelable: true 使用；不传则自动生成 */
  cancelKey?: string
}

/** 请求返回的 Promise：附带 cancel 方法与本次请求的取消标识 */
export interface RequestPromise<T> extends Promise<T> {
  /** 取消当前请求，仅当 cancelable: true 时生效 */
  cancel: () => void
  /** 当前请求的取消标识，可传给 cancelRequest */
  cancelKey: string
}

/** 带 get/post/put/patch/delete 快捷方法的请求函数类型 */
export interface RequestFn {
  <T = unknown>(config: RequestConfig): RequestPromise<T>
  get<T = unknown>(url: string, config?: Omit<RequestConfig, 'url' | 'method'>): RequestPromise<T>
  delete<T = unknown>(
    url: string,
    config?: Omit<RequestConfig, 'url' | 'method'>,
  ): RequestPromise<T>
  post<T = unknown, D = unknown>(
    url: string,
    data?: D,
    config?: Omit<RequestConfig, 'url' | 'method' | 'data'>,
  ): RequestPromise<T>
  put<T = unknown, D = unknown>(
    url: string,
    data?: D,
    config?: Omit<RequestConfig, 'url' | 'method' | 'data'>,
  ): RequestPromise<T>
  patch<T = unknown, D = unknown>(
    url: string,
    data?: D,
    config?: Omit<RequestConfig, 'url' | 'method' | 'data'>,
  ): RequestPromise<T>
}

/** 统一的请求异常，便于调用方按 code 区分处理超时、取消等场景 */
export class RequestError extends Error {
  readonly code: RequestErrorCode
  /** HTTP 状态码（仅 HTTP_ERROR 时存在） */
  readonly status?: number
  /** 触发错误的 axios 请求配置 */
  readonly config?: InternalAxiosRequestConfig
  /** 原始异常，便于排查底层原因 */
  readonly cause?: unknown

  constructor(
    code: RequestErrorCode,
    message: string,
    options: {
      status?: number
      config?: InternalAxiosRequestConfig
      cause?: unknown
    } = {},
  ) {
    super(message)
    this.name = 'RequestError'
    this.code = code
    this.status = options.status
    this.config = options.config
    this.cause = options.cause
  }
}

/** 创建自定义请求实例的配置；其余 axios 原生配置会作为实例默认值透传 */
export interface CreateRequestOptions extends Omit<AxiosRequestConfig, 'signal'> {
  /** 响应数据解包函数，默认返回 response.data，可用于适配后端统一响应结构 */
  unwrapResponse?: <T>(response: AxiosResponse<T>) => T | Promise<T>
}

/** 判断是否为超时错误：排除主动取消（ERR_CANCELED），避免把取消误判成超时 */
function isTimeoutError(error: AxiosError): boolean {
  return (
    error.code === 'ETIMEDOUT' ||
    (error.code === 'ECONNABORTED' &&
      !axios.isCancel(error) &&
      /timeout|timed out|超时/i.test(error.message ?? ''))
  )
}

/** 将 axios 原生错误（及未知异常）统一转换为 RequestError */
function normalizeError(error: unknown): RequestError {
  // 已经是封装后的错误则直接透传，避免重复包装
  if (error instanceof RequestError) return error

  // AbortController 取消产生的 CanceledError
  if (axios.isCancel(error)) {
    const axiosError = error as AxiosError
    return new RequestError('CANCELED', '请求已取消', {
      config: axiosError.config,
      cause: error,
    })
  }

  if (axios.isAxiosError(error)) {
    // 超时：带上配置的超时阈值，给出可读提示
    if (isTimeoutError(error)) {
      const timeout = error.config?.timeout
      return new RequestError(
        'TIMEOUT',
        timeout ? `请求超时（超过 ${timeout}ms），请稍后重试` : '请求超时，请稍后重试',
        {
          status: error.response?.status,
          config: error.config,
          cause: error,
        },
      )
    }

    // 服务端已返回响应但状态码不通过 validateStatus
    if (error.response) {
      const { status, statusText } = error.response
      return new RequestError('HTTP_ERROR', statusText || `请求失败（HTTP ${status}）`, {
        status,
        config: error.config,
        cause: error,
      })
    }

    // 没有响应：断网、DNS 失败、CORS 等网络层异常
    return new RequestError('NETWORK_ERROR', '网络异常，请检查网络连接', {
      config: error.config,
      cause: error,
    })
  }

  return new RequestError('UNKNOWN_ERROR', '请求失败，请稍后重试', { cause: error })
}

/**
 * 合并多个 AbortSignal，任一信号触发 abort 时组合信号即刻 abort。
 * 用于同时支持「调用方传入的 signal」和「封装内部取消」。
 */
function combineSignals(
  signals: (GenericAbortSignal | undefined)[],
): GenericAbortSignal | undefined {
  // 过滤掉未提供的信号
  const valid = signals.filter((signal): signal is GenericAbortSignal => Boolean(signal))
  if (valid.length === 0) return undefined
  if (valid.length === 1) return valid[0]
  // axios 的 GenericAbortSignal 是宽松接口，缺少 reason/throwIfAborted 等 DOM 成员，
  // 运行时与 AbortSignal 兼容，因此此处做类型断言
  return AbortSignal.any(valid as AbortSignal[])
}

/** 自动生成取消标识的序号，保证同一实例的默认标识不重复 */
let autoKeySeq = 0

/** 未传 cancelKey 时，按「方法 + URL + 自增序号」生成唯一标识 */
function createAutoCancelKey(config: RequestConfig): string {
  return `${config.method?.toUpperCase() ?? 'GET'} ${config.url ?? ''}#${++autoKeySeq}`
}

/** 创建一个拥有独立 axios 实例与独立取消池的请求客户端 */
export function createRequest(options: CreateRequestOptions = {}) {
  const {
    // 优先使用环境变量配置接口前缀，未配置时默认走 /api
    baseURL = import.meta.env.VITE_API_BASE_URL ?? '/api',
    timeout = DEFAULT_TIMEOUT,
    unwrapResponse = <T>(response: AxiosResponse<T>) => response.data,
    ...instanceDefaults
  } = options

  const instance: AxiosInstance = axios.create({ ...instanceDefaults, baseURL, timeout })
  /** 仅存放 cancelable: true 的请求：cancelKey -> AbortController */
  const pending = new Map<string, AbortController>()

  // 响应拦截器：成功时解包数据，失败时统一归一化错误后继续抛出
  instance.interceptors.response.use(
    (response) => unwrapResponse(response),
    (error: unknown) => Promise.reject(normalizeError(error)),
  )

  /** 取消指定标识的可取消请求，返回是否命中正在进行的请求 */
  const cancelRequest = (key: string): boolean => {
    const controller = pending.get(key)
    if (!controller) return false
    pending.delete(key)
    controller.abort(new RequestError('CANCELED', '请求已取消'))
    return true
  }

  /** 取消当前实例上所有可取消请求 */
  const cancelAllRequests = (): void => {
    for (const [key, controller] of pending) {
      pending.delete(key)
      controller.abort(new RequestError('CANCELED', '请求已取消'))
    }
  }

  /** 核心请求方法：按 cancelable 决定是否登记可取消控制器 */
  const request = <T = unknown>(config: RequestConfig): RequestPromise<T> => {
    const cancelKey = config.cancelKey ?? createAutoCancelKey(config)
    // 默认不创建 AbortController，因此默认请求不可取消
    const controller = config.cancelable ? new AbortController() : undefined

    if (controller) {
      // 相同 cancelKey 的旧请求仍在进行时，先取消旧请求，避免悬挂（如搜索联想场景）
      const previous = pending.get(cancelKey)
      if (previous) {
        pending.delete(cancelKey)
        previous.abort(new RequestError('CANCELED', '请求已被相同标识的新请求取消'))
      }
      pending.set(cancelKey, controller)
    }

    // 合并调用方 signal 与内部 controller.signal；不可取消时仅透传调用方 signal
    const signal = combineSignals([config.signal, controller?.signal])
    // 响应拦截器已解包 response.data，因此将返回值类型声明为 T
    const promise = instance.request<T, T>({ ...config, signal }) as RequestPromise<T>

    // 请求结束（成功或失败）后从取消池移除，避免内存泄漏
    const cleanup = () => {
      // 校验 controller 是否仍是当前映射，防止误删后续同名请求
      if (controller && pending.get(cancelKey) === controller) pending.delete(cancelKey)
    }
    promise.then(cleanup, cleanup)

    // 给 Promise 挂上取消能力：非 cancelable 请求调用 cancel() 不会产生任何效果
    promise.cancelKey = cancelKey
    promise.cancel = () => {
      if (controller) cancelRequest(cancelKey)
    }
    return promise
  }

  /** 挂载 get/delete/post/put/patch 快捷方法，统一复用 request */
  const requestFn: RequestFn = Object.assign(request, {
    get: <T = unknown>(url: string, config?: Omit<RequestConfig, 'url' | 'method'>) =>
      request<T>({ ...config, url, method: 'get' }),
    delete: <T = unknown>(url: string, config?: Omit<RequestConfig, 'url' | 'method'>) =>
      request<T>({ ...config, url, method: 'delete' }),
    post: <T = unknown, D = unknown>(
      url: string,
      data?: D,
      config?: Omit<RequestConfig, 'url' | 'method' | 'data'>,
    ) => request<T>({ ...config, url, method: 'post', data }),
    put: <T = unknown, D = unknown>(
      url: string,
      data?: D,
      config?: Omit<RequestConfig, 'url' | 'method' | 'data'>,
    ) => request<T>({ ...config, url, method: 'put', data }),
    patch: <T = unknown, D = unknown>(
      url: string,
      data?: D,
      config?: Omit<RequestConfig, 'url' | 'method' | 'data'>,
    ) => request<T>({ ...config, url, method: 'patch', data }),
  })

  return { instance, request: requestFn, cancelRequest, cancelAllRequests }
}

/** 默认客户端：业务代码通常直接使用下面的 request 及取消方法 */
const defaultClient = createRequest()

/** 原始 axios 实例，需要直接访问 axios 能力时使用 */
export const http = defaultClient.instance
/** 带快捷方法的请求函数 */
export const request = defaultClient.request
/** 按 cancelKey 取消指定可取消请求 */
export const cancelRequest = defaultClient.cancelRequest
/** 取消默认客户端上所有可取消请求（例如路由切换、组件卸载时） */
export const cancelAllRequests = defaultClient.cancelAllRequests

export default request
```

使用方式

```typescript
import { request, cancelRequest, cancelAllRequests, RequestError } from '@/utils/request'

// 默认不可取消，超时 10s，直接返回 response.data
const data = await request.get<User>('/users')

// 自定义超时
await request.get<User>('/slow', { timeout: 3000 })

// 可取消请求：三种取消方式
const task = request.get<Result>('/search', { cancelable: true, cancelKey: 'search' })
task.cancel()                 // 方式一：取消当前请求
cancelRequest('search')       // 方式二：按标识取消
cancelAllRequests()           // 方式三：取消全部可取消请求

try {
  await task
} catch (error) {
  if (error instanceof RequestError && error.code === 'CANCELED') {
    // 已取消，按需忽略
  }
}

```

## 集成 `@vueuse/core`

安装命令

```bash:no-line-numbers
pnpm add @vueuse/core
```

修改 `vite.config.ts` 配置

```typescript
// vite.config.ts
import { fileURLToPath, URL } from 'node:url'

import { defineConfig } from 'vite'
// ...

// https://vite.dev/config/
export default defineConfig({
  plugins: [
    // ...
    AutoImport({
      imports: ['vue', 'vue-router'], // [!code --]
      imports: ['vue', 'vue-router', '@vueuse/core'], // [!code ++]
      dts: 'src/types/auto-imports.d.ts',
    }),
    // ...
  ],
  // ...
})

```

## 集成 `dayjs`

安装命令

```bash:no-line-numbers
pnpm add dayjs
```

## 集成 `lodash-es`

安装命令

```bash:no-line-numbers
pnpm add lodash-es
```


## 参考资料

::: details 参考资料

[axios](https://axios.rest/zh/)

[vueuse](https://vueuse.org/)

[dayjs](https://day.js.org/zh-CN/)

[lodash 中文文档](https://www.lodashjs.com/)

:::
