![示意圖](https://www.trimt-nsa.gov.tw/Content/Uploads/StrollArea/Detail/e88150aa-87d1-4a3a-b02a-dd5a2e514745_thumb.jpg)

```
RestaurantTourismInfo {
ID (String): 餐飲店家代碼 ,
Name (String, optional): 餐飲店家名稱 ,
Description (String, optional): 店家簡述 ,
Address (String, optional): 店家地址 ,
ZipCode (String, optional): 郵遞區號 ,
Phone (String, optional): 預約電話 ,
OpenTime (String, optional): 營業時間 ,
WebsiteUrl (String, optional): 店家網站網址 ,
Picture (TourismPicture, optional): 店家照片 ,
Position (PointType, optional): 店家位置 ,
Class (String, optional): 店家分類 ,
MapUrl (String, optional): 店家地圖/簡圖介紹網址 ,
ParkingInfo (String, optional): 停車資訊 ,
City (String, optional): 所屬縣市 ,
SrcUpdateTime (string): 觀光局檔案更新時間(ISO8601格式:yyyy-MM-ddTHH:mm:sszzz) ,
UpdateTime (string): 本平台資料更新時間(ISO8601格式:yyyy-MM-ddTHH:mm:sszzz)
}
TourismPicture {
PictureUrl1 (String, optional): 照片連結網址1 ,
PictureDescription1 (String, optional): 照片說明1 ,
PictureUrl2 (String, optional): 照片連結網址2 ,
PictureDescription2 (String, optional): 照片說明2 ,
PictureUrl3 (String, optional): 照片連結網址3 ,
PictureDescription3 (String, optional): 照片說明3
}
PointType {
PositionLon (number, optional): 位置經度(WGS84) ,
PositionLat (number, optional): 位置緯度(WGS84) ,
GeoHash (String, optional): 地理空間編碼
}
```

```
[
  {
    "ID": "C3_315080000H_000009",
    "Name": "龍潭豆花",
    "Description": "龍潭豆花只賣一種東西，也就是現點現做的古早味豆花，讓饕客把味蕾的重點回歸到豆花本身，豆花滑順綿密，比例調配得很好，帶著微微焦香，豆花出自店家自製，有著自己的特色。",
    "Address": "臺北市中正區汀州路三段239號",
    "OpenTime": "無",
    "Picture": {},
    "Position": {
      "PositionLon": 121.53410339355469,
      "PositionLat": 25.013919830322266,
      "GeoHash": "wsqqm9dkt"
    },
    "ParkingInfo": "N/A",
    "City": "臺北市",
    "SrcUpdateTime": "2021-10-30T01:12:39+08:00",
    "UpdateTime": "2021-10-30T02:10:14+08:00"
  }
]
```
