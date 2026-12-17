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