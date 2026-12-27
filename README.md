https://youtu.be/aonrPouUPzw
<img width="1916" height="1020" alt="image" src="https://github.com/user-attachments/assets/94e96156-cb9d-4081-b9ef-2e9ddcc39ef2" />
製作流程:

匯入像素風素材
將素材包（貓咪角色 cat／cat_walk1～3、雲朵 cloud、旗幟 flag、背景 background、clear_bg）拖進 Assets，在 Inspector 統一設為 Sprite (2D and UI)、Filter Mode: Point (no filter)、Compression: None，最後按 Apply。

搭建主遊戲場景（gameScene）

背景Order in Layer設為 -10 放在最底層。

雲朵平台： 放入 cloud.png，Order in Layer 設為 0 或 1，加上 Box Collider 2D（不勾 Is Trigger，框線貼齊雲面）與 Rigidbody 2D（Body Type 設為 Static），存成 Prefab 後複製排列出往上跳的路線。

終點旗幟： 放入 flag.png 置於關卡頂端，加入觸發用碰撞器並將 Tag 設為 Finish。

玩家角色： 放入 cat_0（調整 Scale 如 0.4, 0.4, 1），加上剛體與碰撞器，並搭配 cat_walk1～3 製作走路動畫。

撰寫並掛載腳本

PlayerController.cs（掛在貓咪）： 控制左右移動、翻轉朝向、跳躍、掉出畫面重新載入 gameScene，以及碰到 Finish 旗幟時切換至 ClearScene。

CameraController.cs（掛在 Main Camera）： 讓攝影機跟著貓咪往上移動。

製作過關場景（ClearScene）
透過 UI → Image 放上 clear_bg.png 並拉滿畫面，在上方疊加 TextMeshPro 文字，再掛載 ClearDirector.cs，偵測滑鼠左鍵點擊後切回 gameScene。

設定 Build Profiles 並存檔
至 File → Build Profiles 加入場景，順序設為 gameScene（0）、ClearScene（1），按 Ctrl + S 儲存場景後測試完整遊玩流程。

相關操作

遊戲操作：

左右移動： 按左右方向鍵控制貓咪移動並自動轉向。

跳躍： 按跳躍鍵（預設通常為空白鍵）往上一層雲朵跳。

過關: 碰到頂端旗幟進入 ClearScene
