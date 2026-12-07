# bibliometrics-legal

Public pages for the **Bibliometrics** Threads API app (Meta app ID 2902969210084829), hosted on GitHub Pages.

| Page | Used for (Meta app settings) |
|---|---|
| `privacy.html` | 隱私政策網址 Privacy Policy URL |
| `terms.html` | 服務條款網址 Terms of Service URL |
| `data-deletion.html` | 資料刪除指示網址 Data deletion instructions URL / 刪除回呼網址 |
| `callback.html` | 重新導向回呼網址 OAuth redirect URI (shows the `code` to paste into the tool) |
| `deauthorize.html` | 解除安裝回呼網址 Uninstall callback URL |

Note: GitHub Pages is static, so `callback.html` only displays the authorization code, and the uninstall/delete callbacks cannot process Meta's signed POST requests. Replace them with a real server endpoint if automated handling is required.
