Microsoft Purview를 통해 새로운 데이터 보안 체계를 구성하는 것은 단순한 작업이 아니라는 것을 잘 아실겁니다.

- 어느 데이터가 중요한건지, 어느 분류 등급으로 데이터를 중요하게 다룰지 체계 정립 [Microsoft Purview Overview page 확인](https://github.com/theseha/MicrosoftPurview/wiki/Microsoft-Purview-Overview)
- 데이터 lifecycle (at rest, in use, in transit) 에 걸친 보호 및 모니터링 방안 마련
- 사용자에게 직접적인 영향도 최소화 대책 및 변화 관리

등의 이유로 시스템만 도입해서 로그를 확인하는 식의 보안 영역과는 다릅니다.

또한 비슷한 이유로, 각기 다른 환경의 기업마다 동일한 정책을 적용하는 경우는 전혀 흔하지 않습니다. 모두 다른 정책으로 운영하게 되는 것이 당연한 영역이라고 볼 수 있습니다.

하지만, 이 복잡한 과정을 빠르고 쉽게 시작하기 위해 사용자 영향도를 최소화하면서 데이터 보안 모니터링을 할 수 있는 방법을 소개하고자 합니다.

### 1. 중요한 파일 종류 및 분포, 그리고 저장 위치 확인하기

![Content Explorer](https://github.com/theseha/MicrosoftPurview/blob/main/Content%20Explorer.png)
![Content Explorer - Preview](https://github.com/theseha/MicrosoftPurview/blob/main/Content%20Explorer%20-%20preview.png)
- Content Explorer에서는 Microsoft 365에 저장되어 있는 중요한 데이터를 확인할 수 있습니다.
- Sensitive Information Type, Sensitivity Label, Retention Label, Trainable Classifier 별로 Matching되는 데이터가 있다면, 그 데이터 수량과 위치도 함께 확인 가능합니다. (따라서, 확인하고 싶은 데이터가 있다면, 미리 Sensitive Information Type 또는 Sensitivity Label을 생성해 두면 됩니다.)
- 현재 (2024년 8월) 기준 Content Explorer가 여전히 데이터를 제공하고 있지만, 추후 이 이름이 Data Explorer로 바뀔 예정이며 UI도 함께 변경될 예정입니다.


### 2. 데이터의 외부 이동 현황 확인하기




### 3. 내부 위험과 관련한 인사이트 얻기


