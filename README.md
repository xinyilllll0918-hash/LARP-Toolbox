
LARP 工具箱 自动更新 / 发布说明
作者：心意 3571434797
================================================

更新源仓库
----------
https://github.com/xinyilllll0918-hash/LARP-Toolbox

工具箱当前版本
--------------
v1.0
（LARP 兼容范围：1.1.1–1.2.3）

版本规则
--------
- 工具箱自身从 v1.0 开始计算
- 下一版：v1.0.1
- 再下一版：v1.0.2
- LARP 兼容版本单独显示，不影响工具箱版本号

客户端行为
----------
- 默认开启“启动时自动检查更新”
- 启动约 2.6 秒后静默检查 GitHub Releases
- 有新版本才弹窗；没有新版 / 没有 Release 不会打扰
- About 页有“立即检查更新”按钮
- 公告弹窗右上角也有“检查更新”
- 发现新版：下载 → SHA-256 校验 → 复制临时 updater
  → 关闭旧版 → 替换 exe → 自动重启
- 更新成功后本地记录 installed-version.txt，同一个 exe 以后可以继续更新
- 更新失败会保留旧版并提示


第一次发布
----------
1. 打开：
   https://github.com/xinyilllll0918-hash/LARP-Toolbox/releases/new

2. 如果只是先存放当前版本，Tag 填：
   v1.0

3. 如果想让已经拿到当前 v1.0 的人立刻自动更新，Tag 填：
   v1.0.1
   （必须大于客户端当前 v1.0）

4. Release title 可填：
   LARP 工具箱 v1.0.1

5. 上传资产：
   LARP工具箱.exe
   （建议只上传一个 exe，工具箱会自动选它）

6. 点击 Publish release
   （不要保存为 Draft，也不要勾 Pre-release）

7. 旧版客户端打开后：
   - 2.6 秒后自动检查到 v1.0.1
   - 弹出更新提示
   - 点“是”自动更新并重启

8. 以后每次更新：
   - 新建 Release，tag 递增，例如 v1.0.2、v1.0.3
   - 上传新的 LARP工具箱.exe
   - Publish
   - 所有人自动更新，不需要逐个发文件


注意
----
- 仓库目前还没有任何 Release，所以手动检查会显示“GitHub 仓库还没有发布 Release”。
  发布第一个 Release 后就不会再报这个。
- 必须是正式 Release；Draft 和 Pre-release 不会被 /releases/latest 选中。
- 第一次别人需要先拿到一个带自更新功能的 exe；
  之后只需要你发 Release，他们不用再收文件。
- 如果 GitHub Release 资产里放了多个 exe，请把工具箱 exe 放第一个或单独上传。
