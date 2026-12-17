-----

| Title     | Tools Jupyter RemoteAccess                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:52:31Z`                               |
| Updated @ | `2026-12-17T09:52:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/893) |

-----

# 远程访问 Jupyter

把 Jupyter 跑在算力更强的服务器上，本地用浏览器或 [VS Code](0889_Tools_Jupyter_VSCode.md)
访问，是常见的工作方式。有两种做法：直接让服务监听外网，或者保持监听本机并用 SSH 隧道转发，**推荐后者**。多用户场景见
[JupyterHub](0066_Tools_Jupyter_JupyterHub.md)。

## 方式一：SSH 端口转发（推荐）

服务端只监听 `localhost`，对外不暴露端口，安全性最好。

``` bash
# 服务器上
jupyter lab --no-browser --port 8888

# 本地机器上：把本地 8888 转发到服务器的 8888
ssh -N -L 8888:localhost:8888 user@server
```

然后在本地浏览器打开 `http://localhost:8888`，使用服务器启动时打印的 token 登录。

| 参数                  | 说明          |
| ------------------- | ----------- |
| `-L 本地端口:目标主机:目标端口` | 本地端口转发      |
| `-N`                | 只转发，不执行远程命令 |
| `-f`                | 转到后台运行      |

服务器上持久运行可以配合 `tmux` / `screen` / `nohup`：

``` bash
tmux new -s jupyter
jupyter lab --no-browser --port 8888
# Ctrl+B 然后 D 脱离会话
```

## 方式二：直接开放访问

``` bash
jupyter lab --no-browser --ip=0.0.0.0 --port=8888
```

直接监听所有网卡后，务必加上认证：

  - 设置密码：`jupyter server password`，把哈希写入配置。
  - 优先通过 HTTPS 访问，或前置 Nginx 反向代理并终止 TLS。
  - 通过防火墙 / 安全组限制来源 IP。

配置文件 `~/.jupyter/jupyter_server_config.py` 中的常用项：

``` python
c.ServerApp.ip = "0.0.0.0"
c.ServerApp.port = 8888
c.ServerApp.open_browser = False
c.ServerApp.root_dir = "/data/notebooks"
```

生成配置文件：`jupyter server --generate-config`。

## Nginx 反向代理要点

Jupyter 依赖 WebSocket 通信，代理时必须透传 `Upgrade` 头，否则内核会一直显示连接中：

``` nginx
location /jupyter/ {
    proxy_pass http://127.0.0.1:8888;
    proxy_set_header Host $host;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

同时在配置里设置 `c.ServerApp.base_url = "/jupyter/"`。

## VS Code 连接远程

  - **Remote - SSH**：整个 VS Code 连到服务器，在服务器环境里直接选内核，最省事。
  - **Existing Jupyter Server**：本地 VS Code 填入远程服务 URL（含 token）。

## 常见问题

| 现象                   | 原因 / 处理                             |
| -------------------- | ----------------------------------- |
| 打不开页面                | 服务绑定在 127.0.0.1 却没做转发；或端口被占用，换端口    |
| 隧道断开后 Notebook 失联    | 服务没放在 tmux 里；Kernel 在服务端仍然运行，重连即可   |
| Kernel 一直 Connecting | 反向代理没有开 WebSocket                   |
| 忘记 token             | `jupyter server list` 查看当前服务与 token |

## Reference

  - [Running a notebook
    server](https://jupyter-server.readthedocs.io/en/latest/operators/public-server.html)
  - [Securing a Jupyter
    server](https://jupyter-server.readthedocs.io/en/latest/operators/security.html)
