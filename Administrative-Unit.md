Administrative Unit (Admin Unit)이란, 하나의 Tenant 안에서 관리자를 여럿 나누어, 각 관리자 별로 관리해야 할 사용자들을 구분하는 단위입니다. 

예를 들어, 'Contoso'라는 그룹은 Contoso Holdings, Contoso Retail, Contoso IT, Contoso Chemical, Contoso Card 등 여러 계열사로 구성되어 있고, 모두가 하나의 Tenant를 사용한다고 생각해봅시다. Contoso의 Tenant에 대한 Global Adminisitrator권한은 Contoso Holdings의 IT Admin이 갖고 있으며, Retail, IT, Chemical, Card 등 각 계열사의 모든 사용자에 대해 정책을 배포할 수도 있고, Activity를 모니터링 할 수도 있습니다. Retail의 보안팀은 Holdings의 Global Administrator가 Retail 직원들에 대한 제어와 모니터링을 하고 싶을 수 있습니다. 그렇자니, IT, Chemical, Card 각 계열사의 보안팀은 자신 회사의 직원들에 대한 정책과 모니터링 권한이 Retail 보안팀에 넘어가는 것을 불편하게 생각 할 수 있습니다. 따라서, 공정하게 각 계열사 보안팀에게 관리 권한을 하나의 Tenant안에 부여할 때 사용할 수 있는 기능이 바로 Admin Unit 입니다.

![Admin Unit](https://github.com/theseha/MicrosoftPurview/blob/main/Admin%20Unit_0.png)

그럼, Admin Unit을 구성해 보겠습니다. 매우 간단합니다.

### 1. Admin Unit 생성

Global Administrator 권한으로 Entra ID 관리 포탈에 접속을 합니다. 메뉴 'ID'에서 '역할 및 관리자', '관리자 단위'를 차례대로 선택합니다. 그리고, Contoso Retail, Contoso IT, Contoso Chemical과 같이 각각 동일한 관리 체계의 범위대로 Admin Unit을 구성하기 위해 '추가'를 선택합니다.

![Admin Unit Creation](https://github.com/theseha/MicrosoftPurview/blob/main/Admin%20Unit_1.png)

각 Admin 사이에 직관적으로 구분할 수 있도록 Unit 이름을 지정합니다. '제한된 관리 관리 단위'의 경우 영어로는 Restricted Management Administrative Units이며, 일부 기능들에 대해 Admin Unit의 관리자 외 Tenant-level의 관리자가 제어할 수 있는 기능을 제한하기 위한 기능입니다. 세부적인 제한 동작은 [Restricted Management Administrative Units in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/admin-units-restricted-management)에서 확인 가능합니다. 대표적으로 Purview의 데이터 보호 기능을 위해 Admin Unit을 구성하는 상황이라면, Restricted Management Administrative Units은 크게 중요하지 않습니다.

![Admin Unit Naming](https://github.com/theseha/MicrosoftPurview/blob/main/Admin%20Unit_2.png)

다음 탭의 '역할 할당'은 해당 Admin Unit에 포함될 사용자들에게 특정 관리 권한을 부여할 때 선택할 수 있지만, 마찬가지로 Purview의 데이터 보호 기능을 위해서는 따로 선택할 권한은 없습니다. '검토 + 만들기' 버튼을 선택하여 Admin Unit 생성을 완료하시면 됩니다.

![Permissions for Admin Unit](https://github.com/theseha/MicrosoftPurview/blob/main/Admin%20Unit_3.png)

### 2. Admin Unit 사용자 추가

Admin Unit을 생성했으니, 각 Admin Unit에 사용자들을 추가해야 합니다. Contoso IT라는 Admin Unit에는 계열사 Contoso IT에 해당하는 전사 직원을 추가해야 하고, Contoso Retail이라는 Admin Unit에는 계열사 Contoso Retail에 해당하는 전사 직원을 추가해야 합니다. 하나의 Admin Unit을 클릭합니다.

![Adding Users](https://github.com/theseha/MicrosoftPurview/blob/main/Admin%20Unit_4.png)

사용자가 적을 경우 한명 한명 수동으로 '구성원 추가'를 통해 추가할 수 있습니다.

그 외 대체적으로는 수 백명, 수 천명, 혹은 수 만명을 추가해야 하는 경우도 있으므로, 대량 작업 또는 다이나믹 기능을 사용합니다. 상단에 "대량 작업"을 선택하면, CSV 형식으로 UPN 입력 후 해당 파일을 업로드 하는 방식으로 대량 추가가 가능합니다. 간단하지만, 이 작업은 [여기](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/admin-units-members-add#add-users-to-an-administrative-unit-in-a-bulk-operation)서 상세 내용 확인 가능합니다.

단, Group으로 일괄등록 하는 경우 Group 자체만 등록될 뿐 해당 Group 안의 사용자들이 추가되는 것은 아니므로, 이 부분 참고하셔야 합니다.

이 때, 각 Admin Unit의 관리자 역할을 수행할 관리자들도 해당 Admin Unit의 사용자로 추가를 해야 합니다. 위 이미지에서는 Grady Archie가 Contoso IT라는 Admin Unit의 관리자이며, Irvin Sayers와 Isaiash Langer가 일반 직원입니다.

### 3. 각 Admin Unit 별 관리자 지정

Purview에서 Admin Unit 을 사용할 수 있는 기능은 아래와 같습니다.

![Admin Unit supports in Purview](https://github.com/theseha/MicrosoftPurview/blob/main/Admin%20Unit%20in%20Purview.png)

먼저, Global Administrator가 각 Admin Unit의 관리자에게 권한을 지정합니다. 해당 권한 범위 내에서 각 Admin Unit은 정책들을 배포하고 사용자들의 행위를 모니터링 하는 등의 관리자 역할을 수행할 수 있습니다. Pre-built된 권한도 있으며, Custom하게 권한을 지정할 수도 있습니다. 각 권한별 수행 가능한 역할의 세부 사항은 여기서 확인 가능합니다. Purview 와 관련해서도 여러 역할들이 있지만, 가장 큰 역할로는 Compliance Administrator를 부여할 수 있습니다. 아래의 Role Group들 중 Compliance Administrator를 선택합니다.

![Purview Role Group](https://github.com/theseha/MicrosoftPurview/blob/main/Purview%20Role%20Group.png)

우측의 패널에 Compliance Administrator가 수행할 수 있는 세부 역할들이 확인됩니다. 그리고, 제일 아래에 Lee Gu 는 Contoso Retail의 Admin이며, Grady Archie는 Contoso IT의 Admin으로 등록이 되어있음을 확인할 수 있습니다. 처음에는 아무 항목이 보이지 않을 것이므로, 위에 Edit 을 선택하여 추가합니다.

![Purview Compliance Admin](https://github.com/theseha/MicrosoftPurview/blob/main/Purview%20Compliance%20Administrator.png)

'Choose Users'에서 각 Admin Unit의 관리자를 선택합니다. 그리고, 그 관리자를 선택한 후 'Assign Admin units'를 선택합니다. 그리고, 해당 Admin Unit을 선택하여 지정합니다.

![Assign Admin Unit](https://github.com/theseha/MicrosoftPurview/blob/main/Assign%20Admin%20Unit.png)

이 작업을 통해 Grady Archie라는 사람은 Contoso IT라는 Admit Unit의 관리자로 지정이 되었으며, Contoso IT 사용자들에 대해 Compliance Administrator 역할 범위 내에서 정책을 배포하고 사용자들의 행위를 모니터링 할 수 있게 되었습니다.

### 4. 각 Admin Unit 별 Purview 정책 배포 및 모니터링

각 Admin Unit의 관리자는 Purview 관리 포탈로 접속을 합니다. 위에 명시된 솔루션 별 기능 중 실제 정책을 배포하고자 하는 기능을 선택하시면 됩니다. 예를 들어, DLP 정책을 배포하겠습니다. Global Admininistrator가 정책 내리는 것과 마찬가지로 정책을 생성 페이지로 이동합니다.

![DLP Policy](https://github.com/theseha/MicrosoftPurview/blob/main/DLP%20Policy.png)

정책을 만드시다 보면, Admin Unit을 할당하는 페이지를 만나게 됩니다. Admin Unit의 관리자로 지정되었을 경우, 이 페이지에 아무 Admin Unit을 지정하지 않을 경우 다음 페이지로 넘어가지 않습니다. 따라서, 무조건 Admin Unit을 지정해야 하며, 자신이 관리할 수 있는 Admin Unit을 선택하면 됩니다. 즉, Admin Unit외의 다른 사용자들에 대해서는 정책을 배포할 수 없고, 자신의 관리 영역에 있는 사용자 대상으로만 정책을 배포하게 됩니다.

![Admin Unit in DLP](https://github.com/theseha/MicrosoftPurview/blob/main/Admin%20Unit%20in%20DLP.png)

따라서, 버튼을 선택하여 Admin Unit을 지정합니다.

![Add Admin Unit](https://github.com/theseha/MicrosoftPurview/blob/main/Add%20admin%20unit.png)

Global Administrator는 본인이 관리하는 정책과 각 Admin Unit의 관리자가 배포한 정책들을 확인할 수 있습니다. 

![Global Admin View](https://github.com/theseha/MicrosoftPurview/blob/main/Global%20Admin%20View.png)
[Global Admin의 View]

![Admin Unit View](https://github.com/theseha/MicrosoftPurview/blob/main/Admin%20Unit%20View.png)
[Admin Unit의 관리자 View]

정책 배포가 끝나고, 실제 사용자들이 DLP 정책에 Matching 되는 활동을 할 경우, 이 로그를 Activity Explorer에서 확인할 수 있습니다. Global Administrator는 모든 Admin Unit의 로그를 확인할 수 있지만, 각 Admin Unit의 관리자들은 본인이 담당하는 Admin Unit의 로그들만 확인할 수 있으며, 다른 Admin Unit의 로그는 확인할 수 없습니다.

![Global Admin Activity Explorer](https://github.com/theseha/MicrosoftPurview/blob/main/Global%20Admin%20Activity%20Explorer.png)
[Global Admin의 Activity Explorer]

![Contoso IT Activity Explorer](https://github.com/theseha/MicrosoftPurview/blob/main/Contoso%20IT%20Activity%20Explorer.png)
[Contoso IT Admin의 Activity Explorer]

![Contoso Retail Activity Explorer](https://github.com/theseha/MicrosoftPurview/blob/main/Contoso%20Retail%20Activity%20Explorer.png)
[Contoso Retail Admin의 Activity Explorer]

이렇게 Admin Unit을 이용하여 동일 Tenant 내에서 여러 계열사 또는 그룹으로 나누어 관리를 따로 할 수 있음을 확인했습니다.




