## 원인

S3에 새 버전을 배포했어도 CloudFront에서 이전 버전을 Caching해서 배포하고 있기 때문에 적용이 되지 않는다.

## 해결방법

Caching 기능을 사용하지 않는다.

## 방법

cloudfront -> behavior -> edit 에 보면 Cache Policy 속성이 있다. 

![image](https://user-images.githubusercontent.com/34783156/104434781-fcedd100-55ce-11eb-9802-b91006191d5c.png)

기존 CachingOptimized인 것을 CachingDisabled로 변경한다

![image](https://user-images.githubusercontent.com/34783156/104434624-c87a1500-55ce-11eb-875b-e3e624894dc5.png)

추후에 배포 후 업데이트 할 일이 빈번하지 않으면 Optimized로 바꿔두는 게 좋을 것 같다.
