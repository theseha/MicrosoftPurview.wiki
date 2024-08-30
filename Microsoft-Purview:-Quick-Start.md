Microsoft Purview를 통해 새로운 데이터 보안 체계를 구성하는 것은 단순한 작업이 아니라는 것을 잘 아실겁니다.

- 어느 데이터가 중요한건지, 어느 분류 등급으로 데이터를 중요하게 다룰지 체계 정립 ([Microsoft Purview Overview page 확인](https://github.com/theseha/MicrosoftPurview/wiki/Microsoft-Purview-Overview))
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
- Content Explorer에서 Content를 확인하기 위해서는 해당 관리자에게 특정 Permission을 부여해야 합니다. 전역 관리자라가 민감할 수 있는 Content 까지 모두 확인하는 것은 너무 많은 권한을 주는 것과도 같기 때문에, Compliance 목적으로 Content Explorer를 직접 모니터링하여 어떤 민감한 정보들이 포함되어 있는지 담당자를 지정하여 운영하기 위함입니다. Content Explorer List Viewer 또는 Content Explorer Content Viewer 권한을 부여해야 합니다. 상세한 설명은 [Content Explorer  - Requirements](https://learn.microsoft.com/en-us/purview/data-classification-content-explorer#permissions) 를 참고하시기 바랍니다.
- 현재 (2024년 8월) 기준 Content Explorer가 여전히 데이터를 제공하고 있지만, 추후 이 이름이 Data Explorer로 바뀔 예정이며 UI도 함께 변경될 예정입니다.


### 2. 데이터의 외부 이동 현황 확인하기

Data Loss Prevention 정책을 통해 데이터의 이동을 탐지하되, 사용자의 데이터 전송 행위를 차단하지 않고 모니터링만 하는 방식으로 빠르게 시작할 수 있습니다.

![DLP Policy](https://github.com/theseha/MicrosoftPurview/blob/main/DLP%20Policy.png)
- Microsoft 365의 DLP는 Exchange email, SharePoint sites, OneDrive accounts, Teams messages, Device, Instance, On-premises repositories, Power BI workspaces에 적용할 수 있습니다.
- 각 DLP 적용 application 별로 사용자에게 영향은 주지 않되 모니터링하는 방법은 모두 다르므로, 지원되는 범위를 확인해야 합니다.
- 그리고, 실제 정책 설정 시, Location 은 한번에 모두 선택하면 안되며, email DLP 정책 배포시 Exchange email만 선택하고, file DLP 정책 배포시 SharePoint sites 또는 OneDrive accounts만 선택하고, device(endpoint) DLP 정책 배포시 Devices만 선택하셔야 합니다.
- 단, Device DLP의 경우 해당 Device가 Microsoft Purview 또는 Microsoft Defender for Endpoint에 **Onboarding이 되어 있어야만 합니다**. ([상세 내용 확인](https://learn.microsoft.com/en-us/purview/device-onboarding-overview))

![Endpoint DLP - conditions](https://github.com/theseha/MicrosoftPurview/blob/main/endpoint%20dlp%20conditions.png)
- Device에 적용할 DLP 정책의 경우 위 이미지처럼 'Content contains'라는 조건을 선택하고 제공되는 Template 또는 미리 정의한 Sensitive Information Type를 선택할 수 있으며, 위 이미지의 경우 '_주민등록번호_', '_운전면허번호_', '_여권번호_' 중 아무거나 1개라도 (Any of these) 포함된 파일을 대상으로 DLP를 탐지하겠다는 의미가 됩니다.
- 조건에는 이 외에도, 'Content is not labeled', 'File type is', 'File extension is', 'Document name contains words or phrases', 'Document size equals or is greater than' 등을 선택할 수 있으며, 이러한 조건들로 모니터링하고자 하는 조건을 조합합니다.
![Endpoint DLP Conditions - File extension is](https://github.com/theseha/MicrosoftPurview/blob/main/endpoint%20dlp%20conditions%20-%20file%20extension%20is.png)
- 예를 들어, 'File extension is' 선택 후 대표적으로 많이 사용하는 파일 확장자를 입력하면, 이 파일들에 대해 탐지가 이루어지는 것을 확인하게 됩니다.

![Endpoint DLP Actions_1](https://github.com/theseha/MicrosoftPurview/blob/main/endpoint%20dlp%20actions_1.png)
- Web browser를 통해 특정 도메인으로 업로드 되는 파일을 탐지하도록 체크 박스를 선택합니다.
- 이 때, 우측의 'Audit Only' 가 중요합니다. 사용자에는 아무 알람이 가지 않으며 차단도 시키지 않지만, 보안 관리자는 해당 로그를 따로 확인 가능합니다.
- 단, Web browser는 Microsoft Edge여야 하며, Google Chrome & Mozilla Firefox의 경우 별도의 Extension을 설치해야 합니다. [상세 내용 확인](https://learn.microsoft.com/en-us/purview/endpoint-dlp-using?tabs=purview#scenario-6-monitor-or-restrict-user-activities-on-sensitive-service-domains)

![Endpoint DLP Actions_2](https://github.com/theseha/MicrosoftPurview/blob/main/endpoint%20dlp%20actions_2.png)
- clipboard 복수, USB 복사/이동, network share 복사/이동, print 에 대한 행위에 대해서도 탐지 가능하도록 체크 박스를 선택합니다.
- 마찬가지로, 모두 'Audit Only'를 선택합니다.

![Endpoint DLP Actions_3](https://github.com/theseha/MicrosoftPurview/blob/main/endpoint%20dlp%20actions_3.png)
- desktop application을 통한 데이터 이동을 탐지하기 위해, restricted app activities도 체크 박스 선택합니다.
- 마찬가지로, 'Audit Only'를 선택합니다.
- 대신, 하단의 User notifications은 'off'로 유지합니다.

![Endpoint DLP Incident Report](https://github.com/theseha/MicrosoftPurview/blob/main/endpoint%20dlp%20report.png)
- Incident Report는 'on'으로 활성화 시키고 alert email을 받고자 하는 group을 선택합니다.
- 아래의 alert 주기 및 원본 파일 첨부 여부는 원하는 대로 선택합니다.

![Endpoint DLP Policy Mode](https://github.com/theseha/MicrosoftPurview/blob/main/endpoint%20dlp%20policy%20mode.png)
- 그 다음, 배포할 정책의 Mode를 simulation mode로 유지 후 아래 'Show policy tips while in simulation mode'는 해제합니다.

정책은 생성하는 과정에서 어느 웹 도메인으로 가는 파일을 탐지할지, 어느 application에 대해 탐지할지 아직 설정하지는 않않습니다.
이 설정은 Purview Portal -> Settings -> Data Loss Prevention에서 진행할 수 있습니다.

![Endpoint DLP Restricted App](https://github.com/theseha/MicrosoftPurview/blob/main/endpoint%20dlp%20restricted%20apps.png)
- Restricted Apps에 모니터링 하고자 하는 App을 추가합니다. 이 때, Process 이름만 입력하면 쉽게 추가할 수 있습니다.

![Endpoint DLP Domain](https://github.com/theseha/MicrosoftPurview/blob/main/endpoint%20dlp%20browser%20domain.png)
- Browser and domain restrictions to sensitive data 항목을 찾고 그 아래 메뉴에서 Service domains를 확인합니다.
- 좌측에 'Allow' 또는 'Block'을 선택할 수 있습니다. 그 아래 추가할 Domain을 Blocklist로 관리하고 싶다면, 'Block'을 선택하고, Allowlist로 관리하고 싶다면 'Allow'를 선택합니다. 별도로 지정하지 않은 그 외 모든 Domain은 그 반대 List로 인식됩니다.

![Endpoint DLP audit file activity](https://github.com/theseha/MicrosoftPurview/blob/main/endpoint%20dlp%20activity%20logs.png)
- 'Audit file acitivity'를 활성화 합니다. 그러면, Activity Explorer에서 더 많은 파일 관련 행위에 대한 로그를 확인할 수 있습니다.

![Activity Explorer](https://github.com/theseha/MicrosoftPurview/blob/main/Activity%20Explorer.png)
- 정책 배포 후 충분히 시간이 지난 뒤, Activity Explorer에서 'DLP rule matched' 항목을 기록된 로그들을 확인합니다.


Exchange Email에 DLP를 적용하여 메일에 대해서도 확인이 가능합니다.

![Exchange DLP](https://github.com/theseha/MicrosoftPurview/blob/main/Exchange%20DLP.png)
- 이번에는 새로운 DLP 정책을 생성할 때 Exchange Email만 선택을 합니다.

![Exchange DLP Actions](https://github.com/theseha/MicrosoftPurview/blob/main/Exchange%20DLP%20Actions.png)
- Rule을 생성할 때, Condition은 원하는 조건으로 선택합니다. Content Contains, Subject Match Patterns, Sender is 등 탐지가 필요한 조건으로 설정하면 됩니다. 상세한 조건은 [Exchange DLP Conditions and Actions](https://learn.microsoft.com/en-us/purview/dlp-exchange-conditions-and-actions#actions-for-dlp-policies) 에서 확인 가능합니다.
- Action에는 사용자에게 영향이 가지 않는 옵션을 선택합니다. 여기서는 Set headers 정도가 사용될 수 있습니다. 임의의 <<"Header Name">>:<<"Header Value">>를 입력합니다.

![Exchange DLP Notification](https://github.com/theseha/MicrosoftPurview/blob/main/Exchange%20DLP%20Notification.png)
- 사용자에게 알람을 피하기 위해서는 User Notification은 비활성화 상태로 유지합니다.
- 대신, Admin이 DLP Alert을 메일로 받아 보기 위해서는 Incident Report에 필요한 항목을 입력 및 선택합니다.
- 아래 Activity Explorer에서 본문 내용까지 확인이 가능하기 때문에 굳이 Report를 사용할 필요는 없습니다.

![Exchange DLP Activity Explorer](https://github.com/theseha/MicrosoftPurview/blob/main/Exchange%20DLP%20Activity%20Explorer.png)
- DLP에 Matching이 되는 이메일이 발송되었다면, Activity Explorer를 통해 로그를 확인할 수 있습니다.

![MDO Explorer](https://github.com/theseha/MicrosoftPurview/blob/main/MDO%20Explorer.png)
- 이메일의 경우, 꼭 DLP의 Activity Explorer가 아니더라도, Microsoft Defender for Office 365가 제공하는 Explorer 에서 모든 메일에 대해 확인이 가능합니다. 
 


### 3. 내부 위험과 관련한 인사이트 얻기

Insider Risk Management는 내부 사용자의 위험한 행위를 모니터링 하는 Tool 입니다.
[MS Learn - Analytics in Insider Risk Management](https://learn.microsoft.com/en-us/purview/insider-risk-management-settings-analytics?tabs=purview-portal) 에서 상세 내용 확인 가능합니다.

![Insider Risk Management - Analytics](https://github.com/theseha/MicrosoftPurview/blob/main/insider-risk-settings-analytics-enable.png)
- Analytics를 위한 Scanning을 활성화 한 후 48시간을 기다립니다.

![Insider Risk Management - overview](https://github.com/theseha/MicrosoftPurview/blob/main/insider-risk-analytics-overview.png)
- Analytics의 Scanning 결과로 위 이미지의 결과를 확인할 수 있습니다.
- 내부의 Microsoft 365 환경에서 사용자들에 의해 행해지는 데이터 관련 행위에 대한 전반적인 모니터링이 가능하고, 어떠한 새로운 데이터 보안 정책을 배포할지 insight를 공유 받습니다.


정리하면,

Microsoft Purview를 처음 도입할 때, 사용자 영향을 최소화 하면서, 데이터 보안 관점에서 어느 정도로 탐지하고 모니터링 할 수 있는지 빠르게 확인할 수 있는 방법을 소개해 드렸습니다.
- Content Explorer를 통해 Microsoft 365에 저장되고 유통되는 파일의 종류와 위험도를 확인할 수 있고
- DLP의 Audit 모드를 통해 중요한 데이터가 어느 경로로 유출되는지 사용자 영향없이 확인도 가능하며,
- Insider Risk Management의 Analytics를 통해 의심스러운 데이터 사용에 대한 전반적인 Insight를 확인 할 수 있습니다.

이를 기반으로, 내부 현황과 위협 요소를 확인하고 기업 환경을 안전하게 관리할 수 있는 정책을 고도화하고 공식적으로 배포하여 사용할 수 있습니다.