# 提交UI
11/7(日) 晚上要上傳圖到F2E

準備3張封面圖
寬 1200px、高 628px

作品描述

投稿頁面
https://2021.thef2e.com/works/team/create

#

# 會議記錄: WEEK1 修正
- [ ] [Home] 補齊城市圖 / Maggie
- [ ] [APP] Router bug修正 / Magge 
- [ ] [List] 篩選功能 Maggie
- [ ] [List] 切版 Joeni
- [ ] [Detail] 切版撈資料與地圖 Pan
- [ ] [UI] 需要沒有圖片時的圖片 / Becky
- [ ] [UI] 手機版的checkbox太小 可以複選 / Becky
- [ ] [UI] 上傳UI資料到F2E / Becky

11/7
- [ ]  "內頁"的搜尋按鈕移除掉 它打字後即時搜尋      Joeni / Becky
- [ ]  左邊篩選需要一個 [ ]全部 (就是全台灣的資料)  Joeni / Becky
- [ ]  首頁的搜尋按鈕不變,保留

# 檔案結構
### 進入點
* App.tsx
### Pages
* 首頁 Home.tsx
* 列表 List.tsx
* 內頁 Detail.tsx
### Css
* src\assets\styles\index.css
### API解說
* api/xxx.tsx 打api存放位置
* 得到資料後要narrowing

# 套件用法
### HeroIcon使用方法
* 找圖 記得名稱
<https://heroicons.com/>
* 文件 <https://github.com/tailwindlabs/heroicons>
```
import { SearchIcon, ChevronRight } from '@heroicons/react/solid'
<SearchIcon className="h-10 w-10" />
```
