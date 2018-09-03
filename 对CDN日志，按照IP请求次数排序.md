您好，从日志里过滤出来的，命令如下。* 可以改为具体的日志文件名。
cat * | awk '{print$2}' | sort | uniq -c | sort -rn