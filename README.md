# 多平台视频发布 Skill

在 Windows 上用统一流程准备多平台投稿：核对目标账号和素材，生成逐平台审核卡，人工确认后才执行。审核 HTML 内嵌封面；能只读取得平台上传空表时，也可附上截图。

## v1.0.0-beta.2 试用说明

Beta 2 增加离线回执核对、合成样例和整包指纹检查。可记录 B 站定时、公开状态、预上传限流和合集成员回读。人工审批和单次提交保护保持原状。此工具不自动重投、不解锁旧记录、不提交合集写入。 解压对应预发布附件，在 Skill 根运行 `python -B verify_distribution.py`。随后运行 `python -B runtime/scripts/test_bili_reconcile.py`，参阅包内 references/B站离线回执.md。独立接收环境仍需验证真实平台。

- 支持 B 站、抖音、微信视频号、小红书、YouTube、X、TikTok 的视频发布流程，以及微信公众号草稿。
- 微信公众号仅创建和核验草稿。TikTok 收件箱需本人在 App 内继续，公开直发取决于平台应用审核和账号权限。
- 这个包已通过独立安装及离线验收；小红书、YouTube、X、TikTok 和本包公众号接口仍待真实账号验真。

从 [Releases](https://github.com/EagleRanger/multiplatform-video-publish/releases) 下载完整 Skill ZIP，解压后先读包内的 `SKILL.md` 和入门接入说明。账号、凭据、素材和业务回执由使用者保存在自己的环境，不随包分发。

第三方来源及许可见包内 `THIRD_PARTY_NOTICES.md`。仓库未给整包另行声明开源许可。

如果这个 Skill 对你有帮助，欢迎点个 Star。
