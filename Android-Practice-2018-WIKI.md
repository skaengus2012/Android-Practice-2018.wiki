
## Kotlin 튜토리얼
### [Kotlin 튜토리얼]은 해당 프로젝트의 학습테스트로서 제공하고 있습니다.

#### 폴더 위치
아래 폴더에서 학습테스트 파일을 확인해볼 수 있습니다.
<img width="400" alt="2018-04-17 17 41 46" src="https://user-images.githubusercontent.com/8651334/38858781-8bd200ae-4267-11e8-9a51-876f36083d4f.png">

#### 학습테스트 순서
다음과 같은 순서로 클래스를 살펴보길 권장 합니다.
- SEUnitTest (Standard Edition 기능을 소개합니다.)
- OOPUnitTest (기본적인 클래스 및 목적에 맞는 여러타입의 클래스 예제를 소개합니다.)
- KeywordChat1UnitTest (코틀린의 기본적인 keyword 예제를 소개합니다.)
- KeywordChat2UnitTest (코틀린의 추가적인 keyword 예제를 소개합니다.)
- ExtensionUnitTest (확장함수 예제를 소개합니다.)
- FunctionalUnitTest (함수형과 관련된 기본적인 예제를 소개합니다.)


## 안드로이드 아키텍처 컴포넌트 (AAC)
### 안드로이드 아키텍처 컴포넌트 사용예제에 대해 소개합니다.

#### 폴더 위치 및 스크린 샷
아래 폴더의 내용과 스크린샷의 기능을 확인해보길 바랍니다.
<img width="800" alt="2018-04-17 17 41 46" src="https://user-images.githubusercontent.com/8651334/44250642-19d01f80-a230-11e8-9371-a093b42c6a5f.png">

#### 사용 컴포넌트 열람
- Room
- MVVM 관련 컴포넌트
- DataBinding 기능
- 기타 응용 예제

## Effective ReactiveX with Kotlin
#### 코틀린으로 RxJava 를 사용한 예제 목록을 학습 테스트로서 제공하고 있습니다.

#### 폴더 위치
기본적으로 하위 폴더의 학습 테스트를 제공하고 있으며, 뷰와 관련된 예제는 ReactiveX 태그가 붙은 이슈 번호 패키지를 참고하길 바랍니다.<br/>
<img width="329" alt="2018-08-17 15 22 21" src="https://user-images.githubusercontent.com/8651334/44250916-649e6700-a231-11e8-895f-067776a92572.png">

#### 학습 테스트에서 제공하는 기능들
- Kotlin 에서의 람다 이점 (SimpleReactiveXUnitTest.kt)
- Hot Observable 테스트 (HotObservableUnitTest.kt)
- 데이터 흐름을 이용한 조건 연산자 관련 테스트 (ConditionExecutionUnitTest.kt)
- 샘플링 컨트롤 관련 테스트 (StreamControlUnitTest.kt)
- 데이터 흐름 변경 테스트 (ConvertExecutionUnitTest.kt)
- RxJava 데이터 상황에 대한 콜백 관련 테스트 (EventUnitTest.kt)
- Bus -> Publisher-Subscribe 패턴 (NxBusUnitText.kt)
- 기타 유틸 성 유닛 테스트 (EtcReactiveXUnitTest.kt)

## Dagger2 에 대한 예제 
### Dagger2 를 이용한 일반 객체 및 안드로이드 컴포넌트의 DI/AOC 를 다룹니다.

#### 학습 테스트 순서
다음과 같은 순서로 확인하길 권장합니다.
- DaggerChapter1Test (기본적인 Dagger component[Inject,Component,Module,Provide] 의 사용예시를 살펴봅니다.)
- DaggerChapter2Test (Subcomponent 및 Binds, MultiBinding 에 대한 예시를 살펴봅니다.)<br/>
위 내용은 아래의 테스트 패키지에 첨부되었습니다.<br/>
<img width="219" alt="2018-09-28 01 00 11" src="https://user-images.githubusercontent.com/8651334/46158954-01850300-c2ba-11e8-9dba-35c6c76c7b59.png"><br/>
- AndroidInject 예시 <br/>
(<strong>AppComponent, PracticeApplication, DaggerTestActivity</strong>를 시작으로 살펴봐야 합니다.)
- 보다 편의성을 가진 ContributeAndroidInjector 를 사용한 AndroidInject 예시 <br/>
(<strong>ContributeAppComponent, PracticeApplication, InjectorModule</strong> 를 시작으로 살펴봐야 합니다.)







 