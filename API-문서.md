- /api/matzip/{pageNumber} - GET(size=12), 평점순으로 sorting ✅
```json
{
  matzips: [
     {id: 1, title: "루피네 한식당", 
      content: "루피가 요리해줘요!", 
      thumbnail: "naver/어쩌구저쩌구", 
      rating: 3.5, price: 10000},....
  ]
}
```
- /api/matzip/category/{categoryId}/{pageNumber} - GET(size=12), 평점순으로 sorting
```json
{
  matzips: [
      {id: 1, title: "루피네 한식당", 
       content: "루피가 요리해줘요!", 
       thumbnail: "naver/어쩌구저쩌구", 
       rating: 3.5, price: 10000},....
  ]
}
```

- /api/matzip - POST ✅
```json
{
  // request
  title: "루피네 한식당",
  content: "가지덮밥, 멘보샤",
  view: 123,
  thumbnail: "https://dkjfkdls",
  naverUrl: "https://djdsl",
  naverRating: "4.39",
  naverComment: "139",
  address: "서울시 어쩌구"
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
  view: 123,
  thumbnail: "https://dkjfkdls",
  naverUrl: "https://dkjfkjl",
  naverRating: "4.39",
  naverComment: 139,
  address: "서울시 어쩌구"
  price: "20000",
  category: "한식",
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

- /api/category - GET ✅
```json 
{
    categories: [ 
      { 
        name: "한식"
      },
      ...
}
