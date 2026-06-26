# xiaohongshu-cover

一个给 Codex 用的小红书封面图生成 Skill。

它会帮你把笔记主题拆成更容易被点击的封面方向，并输出封面文案、设计风格、Image Gen prompt；如果你要求出图，它会直接生成带中文字的小红书封面图。

## 适合谁

- 小红书博主
- 自媒体运营
- AI 工具玩家
- 内容创业者
- 需要批量做封面图的人

## 安装

打开 Codex，新建一个对话，把下面这句话复制给 Codex：

```text
请使用 $skill-installer 从 GitHub 安装这个 Codex Skill：https://github.com/xiangsuoran/xiaohongshu-cover
```

## 用法

在 Codex 里直接这样说：

```text
用 $xiaohongshu-cover 给这篇笔记生成 4 个高点击率封面方向：主题是 AI 工具学习路线，目标用户是小白。
```

也可以直接要求出图：

```text
用 $xiaohongshu-cover 生成一张小红书封面图，主题是“新手别乱学 AI”，风格要强点击、有设计感，字也生成在图里。
```

## 风格列表

|  |  |  |
|---|---|---|
| <img src="assets/style-previews/01-红笔批改.png" width="240" alt="红笔批改风"><br><b>红笔批改风</b><br>红笔圈重点，适合避坑、测评、学习方法。 | <img src="assets/style-previews/02-信息过载拼贴.png" width="240" alt="信息过载拼贴风"><br><b>信息过载拼贴风</b><br>大量信息聚向中心，适合 AI、工具、效率内容。 | <img src="assets/style-previews/03-高级杂志封面.png" width="240" alt="高级杂志封面风"><br><b>高级杂志封面风</b><br>干净光影和编辑感排版，适合个人品牌、职场、生活方式。 |
| <img src="assets/style-previews/04-便签清单.png" width="240" alt="便签清单风"><br><b>便签清单风</b><br>纸张、便签、勾选符号，适合攻略和收藏型笔记。 | <img src="assets/style-previews/05-前后对比.png" width="240" alt="前后对比风"><br><b>前后对比风</b><br>左右强对比，适合改造、穿搭、健身、学习成果。 | <img src="assets/style-previews/06-截图证据.png" width="240" alt="截图证据风"><br><b>截图证据风</b><br>截图、红框、光标和批注，适合教程、数据增长、运营复盘。 |
| <img src="assets/style-previews/07-高级产品陈列.png" width="240" alt="高级产品陈列风"><br><b>高级产品陈列风</b><br>产品近景和真实光影，适合美妆、护肤、数码、好物。 | <img src="assets/style-previews/08-实测对比.png" width="240" alt="实测对比风"><br><b>实测对比风</b><br>样品、勾叉、测试桌面，适合真实测评和避雷。 | <img src="assets/style-previews/09-镜子自拍批注.png" width="240" alt="镜子自拍批注风"><br><b>镜子自拍批注风</b><br>镜子自拍加手绘批注，适合穿搭、妆容、体态。 |
| <img src="assets/style-previews/10-情绪人像.png" width="240" alt="情绪人像风"><br><b>情绪人像风</b><br>人物情绪明确，适合成长、关系、职场情绪、观点内容。 | <img src="assets/style-previews/11-粗黑海报.png" width="240" alt="粗黑海报风"><br><b>粗黑海报风</b><br>粗黑大字和强对比色块，适合反常识、吐槽、强观点。 | <img src="assets/style-previews/12-日记快照.png" width="240" alt="日记快照风"><br><b>日记快照风</b><br>照片、胶带、纸张拼贴，适合生活方式、旅行、成长记录。 |
| <img src="assets/style-previews/13-地图票根拼贴.png" width="240" alt="地图票根拼贴风"><br><b>地图票根拼贴风</b><br>地图、票根、路线拼贴，适合旅行、探店、本地生活。 | <img src="assets/style-previews/14-食物近景冲击.png" width="240" alt="食物近景冲击风"><br><b>食物近景冲击风</b><br>食物纹理近景和菜单招牌字，适合美食、菜谱、探店。 | <img src="assets/style-previews/15-家居场景批注.png" width="240" alt="家居场景批注风"><br><b>家居场景批注风</b><br>真实房间加箭头圈选，适合装修、收纳、租房改造。 |
| <img src="assets/style-previews/16-预算拆解板.png" width="240" alt="预算拆解板风"><br><b>预算拆解板风</b><br>收据、计算器、价格标签，适合省钱、预算、成本拆解。 | <img src="assets/style-previews/17-极简高级.png" width="240" alt="极简高级风"><br><b>极简高级风</b><br>大量留白和单一强主体，适合高端品牌、香水、护肤、个人 IP。 | <img src="assets/style-previews/18-可爱贴纸.png" width="240" alt="可爱贴纸风"><br><b>可爱贴纸风</b><br>圆润贴纸和柔和颜色，适合学生党、母婴、手账、轻生活。 |
| <img src="assets/style-previews/19-暗调闪光灯.png" width="240" alt="暗调闪光灯风"><br><b>暗调闪光灯风</b><br>夜间闪光灯和高反差，适合潮流、妆容、夜生活、强观点。 | <img src="assets/style-previews/20-医美护肤专家.png" width="240" alt="医美护肤专家风"><br><b>医美护肤专家风</b><br>干净专业的诊室和护肤科普感，适合护肤、医美、健康。 | <img src="assets/style-previews/21-课堂板书.png" width="240" alt="课堂板书风"><br><b>课堂板书风</b><br>黑板、白板、重点标记，适合学习方法、考试、知识点。 |
| <img src="assets/style-previews/22-路线图规划.png" width="240" alt="路线图规划风"><br><b>路线图规划风</b><br>路线、节点、日历和计划卡片，适合学习路线、副业路线、成长规划。 | <img src="assets/style-previews/23-开箱平铺.png" width="240" alt="开箱平铺风"><br><b>开箱平铺风</b><br>包装盒、配件、产品平铺，适合好物、数码、美妆、文具。 | <img src="assets/style-previews/24-红旗避雷.png" width="240" alt="红旗避雷风"><br><b>红旗避雷风</b><br>红旗、叉号、警示贴纸，适合避雷、反种草、消费提醒。 |

## 说明

- 这个项目是 Codex Skill，不是独立 Web 应用。
- 这个 Skill 使用 Codex 自带的图片生成能力，必须在 Codex 里登录账号后使用。
- 如果你是通过 API 方式使用 Codex，不能调用 Codex 自带的图片生成能力，只能让 Skill 输出封面方案和生图 prompt。
- 真实使用时，Codex 会根据你的笔记主题重新生成封面方向和 prompt。
