# 启动参数

````

./zebra --help
Usage of ./zebra_darwin_amd64-0.1-pre:
  -address string
        Consul Agent 地址 (default "127.0.0.1:8500")
  -alsologtostderr
        log to standard error as well as files
  -bootstrap string
        bootstrap类型，可选值为file|zk|consul (default "file")
  -file string
        指定配置文件，默认在当前目录下查找，如果为绝对路径则直接读取。 (default "proxy.ini")
  -log_backtrace_at value
        when logging hits line file:N, emit a stack trace
  -log_dir string
        If non-empty, write log files in this directory
  -logtostderr
        log to standard error instead of files
  -root string
        Consul key root路径 (default "zebra/bootstrap")
  -stderrthreshold value
        logs at or above this threshold go to stderr
  -v value
        log level for V logs
  -vmodule value
        comma-separated list of pattern=N settings for file-filtered logging
  -zkRoot string
        zNode root路径 (default "/zebra/bootstrap")
  -zkUrls string
        多个地址用逗号分隔 (default "127.0.0.1:2181")

```