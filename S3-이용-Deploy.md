## S3

정적파일 배포 용도.
index.html을 배포함으로써 정적 사이트도 배포 가능.

## S3의 URL
http://lifemanagerfe.s3-website.ap-northeast-2.amazonaws.com/
이런식으로 나온다. 이를 내가 원하는 domain으로 하려고 IP주소를 찾아 하려 했지만 IP주소가 가리키는 곳은 AWS S3 메인 페이지이다.

## cloudfront
IP 호스팅같은 것 위해 cloudfront를 통해 url 생성
d3pr41i1pi6kdu.cloudfront.net 과 같이 생성된다. 이 IP는 내 고유한 ip