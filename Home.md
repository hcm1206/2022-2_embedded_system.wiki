2022-2학기 웹기반임베디드시스템 위키입니다.

## HACCP 연계 실시간 온습도 모니터링 시스템

### 개요

중간고사 공통 프로젝트로 진행하는 온습도 측정 및 사진 촬영 임베디드 시스템입니다.

### 진행 목표
  
HACCP과 연계하여 실시간 온습도 모니터링 및 데이터베이스 저장, 필요하다면 카메라를 이용한 현장 촬영 기능 구현
  
### 진행 사항 요약
> - 라즈베리파이 플랫폼을 활용하여 시스템 구축
> - Putty, VNC Viewer를 이용하여 PC로 원격 제어
> - DHT11 센서를 이용하여 온도 및 습도 측정
> - Node-Red를 이용하여 웹 기반 서버 구축 및 대시보드 구현
> - MariaDB를 이용하여 온도와 습도를 저장할 DB 구축 및 Node-Red와 연계
> - USB 카메라를 이용하여 이미지 촬영 및 대시보드 출력

### 진행 내용
  
세부 진행 사항은 각 위키 페이지 참조
  
#### 2022-09-21 : 라즈베리파이 환경 구성  
https://github.com/hcm1206/2022-2_embedded_system/wiki/2022-09-21-%EC%88%98%EC%97%85-%EC%8B%A4%EC%8A%B5-%EB%B3%B4%EA%B3%A0%EC%84%9C  
  
#### 2022-09-28 : DHT11 센서 연결 및 온습도 측정
https://github.com/hcm1206/2022-2_embedded_system/wiki/2022-09-28-%EC%88%98%EC%97%85-%EC%8B%A4%EC%8A%B5-%EB%B3%B4%EA%B3%A0%EC%84%9C  
  
#### 2022-10-05 : Node-Red 서버 구축 및 라즈베리파이 연동
https://github.com/hcm1206/2022-2_embedded_system/wiki/2022-10-05-%EC%88%98%EC%97%85-%EC%8B%A4%EC%8A%B5-%EB%B3%B4%EA%B3%A0%EC%84%9C  
  
#### 2022-10-12 : Node-Red 상에서 대시보드 구현 및 데이터베이스 구축  
(대시보드)  
https://github.com/hcm1206/2022-2_embedded_system/wiki/2022-10-12-%EC%88%98%EC%97%85-%EC%8B%A4%EC%8A%B5-%EB%B3%B4%EA%B3%A0%EC%84%9C-(%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C)  
  
(데이터베이스)  
https://github.com/hcm1206/2022-2_embedded_system/wiki/2022-10-12-%EC%88%98%EC%97%85-%EC%8B%A4%EC%8A%B5-%EB%B3%B4%EA%B3%A0%EC%84%9C-(%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4)  
  
#### 2022-10-19 : 카메라 연결 및 이미지 출력  
https://github.com/hcm1206/2022-2_embedded_system/wiki/2022-10-19-%EC%88%98%EC%97%85-%EC%8B%A4%EC%8A%B5-%EB%B3%B4%EA%B3%A0%EC%84%9C  