# 安裝所需材料

**作者提示：探索Linux和利用開源軟件（Open Source Software）是對你有益的，但請預備後備方案，並為自己家庭使用空間（尤其是你的伴侶、長輩及小童的適應性及習慣）進行評估，且應為自己的操作負責**

你需要：

* 你的USB隨身碟（USB手指）
* 一部可使用Windows的電腦（若有，但不強制）
* 要安裝Bazzite （或TwinLeaf Desktop）的電腦
* 穩定網絡（用於鏡像更新）

此外，用戶或需要具備命令行輸入的能力或**想學習Linux命令行輸入實務**的心態，及獨立思考和尋求幫助（包括使用AI）的能力。


# 操作步驟

## 1.下載你的Bazzite 版本

前往Bazzite官網[https://bazzite.gg/](https://bazzite.gg/)，並根據網站的詢問問題選擇合適ISO版本，根據你的電腦配置（顯示卡牌子、處理器牌子及使用模式）。

TwinLeaf Desktop 的Bazzite 類別是：「Desktop Or Laptop」、「Nvdia」、「GTX1080 or Older」、「KDE」，但選擇錯誤並非嚴重問題，因為稍後改為TwinLeaf Desktop 理論上不會受到影響。

## 2.將ISO檔案寫入USB手指

Bazzite建議採用「Fedora Media Writer」（Fedora官方的寫入工具），但TwinLeaf 官方建議使用Ventoy，原因是：


* 可再入多個作業系統ISO檔案，即硬碟越大，所寫入的ISO就越多
* 之後探索Linux時只需直接在USB內最大容量的分區內，剷除或加入作業系統的ISO檔案，操作簡單。
* 可作為撤退至Windows系統的保險措施，Ventoy 客觀上已取締「Windows 媒體製作工具」（Windows 11 Media Creation Tool）的功能，特別是製作時幾乎卡頓。
* 支援主流品牌主板的安全證書（Secure Boot），可用作救援Windows系統的方式。

為確保使用Fedora系列作業系統時的穩定性，建議你定期更新Ventoy手指版本，有關詳情請參考官網建議。

**敬請留意：請使用可信的搜尋引擎搜尋 Ventoy。[https://www.ventoy.net/cn/](https://www.ventoy.net/cn/) 是唯一官方網站。請勿從第三方軟件站下載，以免夾帶惡意程式。**

若你使用的搜尋引擎將第三方軟件站排在官方網站之前，請手動確認網址是否為 ventoy.net。


之後，跟蹤指示預備一個用量達16GB以上的USB手指，插入你的電腦。

然後**解壓縮**你的Ventoy檔案，啟動（執行）**Ventoy2Disk.exe**，並按以下畫面指示安裝。

![alt](https://www.ventoy.net/static/img/ventoy2disk_cn.png)

**重要提示：請務必檢查要安裝Ventoy的USB是否有重要資料——此操作不可逆轉！**

### 安裝完成後的操作 

Ventoy 安裝完成後，USB 會被分為兩個分區：一個是 Ventoy 引導分區（約 32MB），另一個是 資料分區（剩餘空間，即容量最大的分區）。你只需要將 ISO 檔案複製到資料分區即可。

|操作步驟|內容|
|------|------|
|1：插入USB並等待掛載|在 Windows 的檔案總管中，應看到一個新的磁碟機（標籤可能為 Ventoy 或 VTOYEFI）|
|2：複製 ISO|將 Bazzite 的 ISO 檔案（或其他 Linux ISO）直接拖曳到該磁碟機的最大容量分區（**請勿塞入**有其他檔案的分區，必須是空白的）|
|3：安全移除USB|在 Windows 的檔案總管內，將已複製ISO的分區按下「安全移除」或適用按鈕（或者從你的「加速球」（僅適用於已安裝國產防毒軟件的電腦）安全移除U盤），取消掛載，才能移除USB手指|