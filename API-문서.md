- /api/matzip/{pageNumber} - GET(size=12), 평점순으로 sorting
```json
{
  matzips: [
     {id: 1, title: "루피네 한식당", content: "루피가 요리해줘요!", url: "naver/어쩌구저쩌구", rating: 3.5},....
  ]
}
```
- /api/matzip/category/{categoryId}/{pageNumber} - GET(size=12), 평점순으로 sorting
```json
{
  matzips: [
     {id: 1, title: "루피네 한식당", content: "루피가 요리해줘요!", url: "naver/어쩌구저쩌구", rating: 3.5},....
  ]
}
```

- /api/matzip - POST
```json
{
  // request
  title: "루피네 한식당",
  content: "가지덮밥, 멘보샤",
  thumbnail: "썸네일 이미지 주소",
  naverUrl: "네이버 지도 주소",
  naverRating: "네이버 평점",
  naverComment: "네이버 리뷰 개수",
  price: "20000",
  category: "한식"
}
```

- /api/matzip/{matzipId} - GET
```json
{
  id: 1,
  title: "루피네 한식당",
  content: "루피가 요리해줘요!",
  viewCount: 123,
  rating: 3.5,
  comments : {id: 1, content: "존맛!!", rating: "3.5"}, ......
}
```

- /api/matzip/{matzipId} - PUT(PATCH)
```json
{
  title: "루피네 외식당",
  content: "루피가 요리 못해줘요"
}
```

- /api/matzip/{matzipId} - DELETE

- /api/matzip/{matzipId}/reviews - POST
```json
{
  content: "존맛!!",
  rating: "3.5"
}
```

- /api/matzip/{matzipId}/reviews/{matzipReviewId} - PUT(PATCH)
```json
{
  content: "노맛!!",
  rating: "1.5"
}
```

- /api/matzip/{matzipId}/reviews/{matzipReviewId} - DELETE

- /api/category - GET
```json 
{
    categories: [ 
      { id : 1,
        name: "한식"
      },
      ...
}
