V2rayN (Windows & Linux)
===


Step1: 下載 V2rayN
---
前往[V2rayN GitHub釋出頁面](https://github.com/2dust/v2rayN/releases)下載V2rayN應用程式。

<img alt="img_2.png" src="img_2.png" width="700"/>

> 建議使用最新版本的V2rayN以確保最佳性能和安全性。

V2rayN版本眾多, Windows用戶請下載包含`windows`的檔案, Linux用戶請下載包含`linux`的檔案。

對於x64架構的系統, 請下載包含`64`的檔案(紅色框); 對於ARM架構的系統, 請下載包含`arm`的檔案(綠色框)。

<img alt="img_3.png" height="600" src="img_3.png"/>

> ### 在第一次使用時建議先手動檢查一次更新
> 
> 點擊`帮助` > `检音更新`<br>
> <img alt="img_16.png" src="img_16.png" width="500"/>
> 
> 點擊`检音更新`, 程式將自動為您下載並安裝更新, 等待完成即可<br>
> <img alt="img_17.png" src="img_17.png" width="500"/>

Step2: 配置 V2rayN 訂閱連結
---
1. 於網站 https://vpn.cocomine.cc 上選擇一任何一個已開啟的節點

2. 點擊`下載設定檔`

3. 點擊`機場訂閱 (V2rayN)`<br>
   <img alt="img_10.png" src="img_10.png" width="600"/>

4. 點擊`顯示`將會展示二維碼以及連結<br>
   <img alt="img_11.png" src="img_11.png" width="400"/>


Step3: 匯入訂閱連結至 V2rayN
---
1. 點擊以下按鈕複製連結<br>
   <img alt="img_12.png" src="img_12.png" width="400"/>

2. 打開V2rayN應用程式

3. 點擊`配置项` > `从剪贴板导入分享链接`
   
   > 或者直接於程式上按下鍵盤上的`Ctrl + V`
   
   <img alt="img_13.png" src="img_13.png" width="600"/>

4. 點擊`订阅分组` > `更新全部订阅(不通过代理)`<br>
   <img alt="img_14.png" src="img_14.png" width="600"/>

5. 當你成功看見所有節點資訊時即代表成功匯入<br>
   <img alt="img_15.png" src="img_15.png" width="600"/>


Step4: 連接節點
---
1. 在程式介面中選擇你要連接的節點(前題節點已開啟), 然後按下鍵盤上的`Enter`按鈕, 或者按下滑鼠右鍵選擇`设为活动`<br>
   <img alt="img_18.png" src="img_18.png" width="600"/>
   <img alt="img_19.png" src="img_19.png" width="600"/>

2. 在程式底部`系統代理`選單中選擇`自动配置系统代理`代理<br>
   <img alt="img_20.png" src="img_20.png" width="600"/>

3. 當你成功連接後你將看到`当前延迟`將有一個數值<br>
   <img alt="img_21.png" src="img_21.png" width="600"/>


其它設置
---
以下為可選設定, 可視情況設定


### 設置路由模式
在程式底部`路由`選單中選擇`全局(Global)`, `黑名单(Blacklist)` 或 `绕过大陆(Whitelist)`

<img alt="img_22.png" src="img_22.png" width="600"/>

+ 全局(Global): 所有數據都會通過翻牆軟件
+ 黑名单(Blacklist): 只有被大陸封鎖的網站數據會通過翻牆軟件, 其他數據直接連接
+ 绕过大陆(Whitelist): 只有大陸的網站數據會直接連接, 其他數據會通過翻牆軟件


### 設置Tun模式
在程式底部點擊`启用 Tun`, 此時程式將要求系統管理員權限, 點擊`是`後程式將會自動安裝Tun驅動, 安裝完成後即可使用Tun模式

程式重新啟動後您可能需要再次點擊`启用 Tun`

<img alt="img_23.png" src="img_23.png" width="600"/>

Tun模式將會創建一個虛擬網路介面, 讓所有數據都通過翻牆軟件, 不會影響到其他應用程式的網路連接

此時`系統代理`的選項將沒有效果, 因為所有數據都會通過翻牆軟件, 不論你選擇了哪一個選項

此功能是為了解決某些應用程式不支援系統代理的問題, 讓這些應用程式也能夠翻牆

如果你不想使用Tun模式, 只需要再次點擊`启用 Tun`來關閉Tun模式即可, 此時程式將會解除安裝Tun驅動, 你可以再次選擇`系统代理`的選項來設定路由模式

---

更多設定請參閱 [V2rayN官方Wiki](https://github.com/2dust/v2rayN/wiki)