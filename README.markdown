## How to

### 本地开发环境

本机使用系统 Ruby 2.6 + Bundler 2.4.22，依赖装在 `.bundle/gems`，RubyGems 走清华 TUNA 镜像。相关配置与兼容补丁都在 `.bundle/`（已 gitignore），不会改动仓库文件。

```bash
# 首次安装依赖（已安装可跳过）
.bundle/dev.sh install

# 本地预览 http://localhost:4000
.bundle/dev.sh exec rake preview

# 生成静态站点到 public/
.bundle/dev.sh exec rake generate
```

`.bundle/dev.sh` 会自动带上 Bundler 2.4.22、RubyGems 镜像，以及 Xcode 26 SDK 与 Python 3.13 的本地兼容补丁，日常命令统一用它执行即可。

### new post

```bash
$ .bundle/dev.sh exec rake new_post["blog title"]
$ .bundle/dev.sh exec rake preview
$ .bundle/dev.sh exec rake generate
$ .bundle/dev.sh exec rake deploy
```
