아래는 네가 준 글 **형식 그대로**에, 말했던 보충 내용만 자연스럽게 녹여서 다듬은 버전이야.  
(핵심 구조/톤은 그대로 유지하면서, “신화 깨기 + WeakPtr 비용 + 키 동기화” 정도만 추가함.)

---

# 🚀 [언리얼엔진] AI 성능 최적화(Caching)와 블랙보드 키 관리 전략

> ## **학습 키워드**
>
> *   `Object Caching (객체 캐싱)`: 비용이 비싼 연산 결과를 저장해두고 재사용하여 성능을 높이는 기법.
> *   `TWeakObjectPtr (약한 참조)`: 참조하던 객체가 소멸(Destroy)되면 자동으로 `nullptr`이 되어 댕글링 포인터 문제를 방지하는 스마트 포인터.
> *   `Blackboard (블랙보드)`: Behavior Tree에서 사용하는 AI의 메모리 저장소.
> *   `Magic String (매직 스트링)`: 코드 내에 하드코딩된 문자열 리터럴. 오타 발생 위험이 높고 유지보수가 어렵다.

> 💡 **학습 노트**
>
> 이번 포스트에서는 **Fabrication** 프로젝트 개발 과정에서 진행된 두 가지 중요한 리팩토링 사례를 다룹니다.
> 1. 매 프레임 무거운 액터 검색 함수를 호출하던 **`BlinkHunter`의 성능 최적화**.
> 2. 문자열 오타로 인한 AI 버그를 방지하기 위한 **Blackboard Key 상수화**.
> 이 두 가지는 AI 로직의 퍼포먼스와 안정성을 동시에 잡는 필수 테크닉입니다.

---

## **1. BlinkHunter 성능 최적화: `GetAllActorsOfClass` 줄이기**

`BlinkHunter` 몬스터는 "플레이어가 나를 보고 있는가?"(`IsBeingWatchedByPlayers`)를 지속적으로 체크해야 합니다. 초기 구현에서는 이를 위해 매 틱(Tick)마다 월드의 모든 플레이어를 검색했습니다.

### 🔴 **기존 방식의 문제점**

```cpp
// 매 프레임(Tick) 실행됨 -> 매우 무거움!
UGameplayStatics::GetAllActorsOfClass(GetWorld(), APlayerCharacter::StaticClass(), FoundActors);
```

*   `GetAllActorsOfClass`는 내부적으로 해당 월드의 액터들을 순회하면서, 지정한 클래스타입만 필터링해 `OutActors`에 채워 넣습니다.
*   이 함수는 엔진 내부에서도 자주 사용되며 “무조건 쓰면 안 되는 금지 API”는 아니지만, 액터 수가 많을수록 선형으로 비용이 증가하므로 **AI가 여러 개 있고, 매 프레임 호출되는 상황**에서는 성능 병목이 될 수 있습니다.

### 🟢 **최적화 전략: Interval Caching + TWeakObjectPtr**

검색 빈도를 줄이고(캐싱), 검색된 객체의 유효성을 안전하게 관리하기 위해 `TWeakObjectPtr`를 사용합니다.

***

### 1️⃣ **헤더 선언 (Header)**

```cpp
// MonsterBlinkHunter.h

protected:
    // 일반 포인터 대신 WeakPtr를 사용하여 객체 소멸 시 안전성 확보
    TArray<TWeakObjectPtr<AFlashLight>> CachedFlashLights;
    TArray<TWeakObjectPtr<APlayerCharacter>> CachedPlayers;

    float LastCacheUpdateTime = 0.0f;
    float CacheUpdateInterval = 1.0f; // 1초마다 갱신
```

***

### 2️⃣ **캐싱 로직 구현 (CPP)**

```cpp
// MonsterBlinkHunter.cpp

bool AMonsterBlinkHunter::IsBeingWatchedByPlayers()
{
    // 정해진 주기(1초)마다만 캐시 갱신
    float CurrentTime = GetWorld()->GetTimeSeconds();
    if (CurrentTime - LastCacheUpdateTime > CacheUpdateInterval)
    {
        UpdateActorCaches();
        LastCacheUpdateTime = CurrentTime;
    }

    // 캐시된 플레이어 목록 순회
    for (const TWeakObjectPtr<APlayerCharacter>& WeakPlayer : CachedPlayers)
    {
        // Get()은 객체가 살아있으면 포인터를, 죽었으면 nullptr를 반환
        if (APlayerCharacter* Player = WeakPlayer.Get())
        {
            if (IsPlayerLookingAtMe(Player)) return true;
        }
    }
    return false;
}

void AMonsterBlinkHunter::UpdateActorCaches()
{
    CachedPlayers.Reset();
    
    // 무거운 검색 함수는 1초에 한 번만 호출
    TArray<AActor*> FoundActors;
    UGameplayStatics::GetAllActorsOfClass(GetWorld(), APlayerCharacter::StaticClass(), FoundActors);

    for (AActor* Actor : FoundActors)
    {
        if (APlayerCharacter* Player = Cast<APlayerCharacter>(Actor))
        {
            CachedPlayers.Add(Player);
        }
    }
    
    // 로그는 Verbose 레벨로 설정하여 평소에는 출력되지 않게 함
    FC_LOG_NET(Verbose, TEXT("Actor Cache Updated. Player Count: %d"), CachedPlayers.Num());
}
```

> #### 💡 **학습 TIP: `TWeakObjectPtr`를 사용하는 이유 + 주의점**
>
> * 플레이어가 게임 도중 접속을 종료하거나 사망하여 `Destroy()`될 수 있습니다.  
>   일반 포인터(`APlayerCharacter*`)로 저장해두면, 해당 객체가 메모리에서 해제된 후 접근 시 **크래시(Crash)**가 발생합니다.
> * `TWeakObjectPtr`는 대상이 소멸되면 내부 인덱스를 통해 자동으로 유효하지 않음을 감지할 수 있어 안전합니다.
> * 대신 `.Get()` / `.IsValid()` 호출 시마다 `GUObjectArray`를 조회하기 때문에 **단순 raw 포인터 접근보다는 약간의 비용이 있습니다.**
>   지금 예제처럼 “1초에 한 번 캐시 갱신 + 수십 개 이하의 요소를 순회” 수준에서는 충분히 싸지만, 수천 개 단위로 매 프레임 호출하는 경우에는 구조를 다시 설계하는 편이 좋습니다.

> #### 💡 **보너스 TIP: `GetAllActorsOfClass` 신화 깨기**
>
> * `GetAllActorsOfClass`는 예전에는 전체 액터를 매번 선형 탐색해서 “무조건 느리다”는 인식이 강했지만, 최근 버전에서는 해시 버킷을 사용하도록 개선되어 **합리적인 액터 수(수십 개 수준)**에서는 몇 마이크로초 단위로 충분히 처리 가능합니다.
> * 중요한 것은 “함수 자체를 금기시하는 것”이 아니라,  
>   - 얼마나 자주 호출하는지(Tick vs 주기적 호출),  
>   - 한 번에 얼마나 많은 액터를 대상으로 얼마나 무거운 연산을 하는지  
>   를 프로파일링으로 확인하고, 필요할 때만 **캐싱/간격 조절/필터링**을 적용하는 것입니다.

***

## **2. Blackboard Key 관리: 매직 스트링 제거**

AI 컨트롤러에서 Blackboard의 값을 읽거나 쓸 때, 키 이름을 문자열(`TEXT("KeyName")`)로 직접 입력하는 것은 위험합니다. 오타가 나도 컴파일 에러가 발생하지 않아 디버깅이 어렵기 때문입니다.

### 🔴 **기존 방식 (매직 스트링)**

```cpp
// 오타 위험! "TargetPlaer"라고 적어도 컴파일은 성공함 -> 런타임에 동작 안 함
BlackboardComp->SetValueAsObject(TEXT("TargetPlayer"), Player);
```

***

### 🟢 **개선 방식: `namespace`와 `inline const`**

키 이름을 한곳에 모아두고 상수로 관리하면 자동 완성 기능을 사용할 수 있고, 오타 문제를 원천 차단할 수 있습니다. 또한 **블랙보드 에셋에 실제로 존재하는 키 이름과 이 상수들을 1:1로 맞추는 규칙만 지키면**, 팀원이 바뀌어도 어디서 어떤 키를 쓰는지 추적하기 쉬워집니다.

***

### 1️⃣ **키 정의 헤더 파일 생성**

```cpp
// MonsterBlackboardKeys.h
#pragma once

#include "CoreMinimal.h"

namespace MonsterBBKeys
{
    // C++17 이상에서는 헤더에 inline 변수 정의 가능 (중복 정의 에러 없음)
    
    // [공통 키]
    inline const FName TargetPlayer = FName("TargetPlayer");
    inline const FName SeenPlayer = FName("SeenPlayer");
    inline const FName LastStimulusLocation = FName("LastStimulusLocation");

    // [SoundHunter 전용]
    inline const FName bHasHeardSound = FName("bHasHeardSound");
    inline const FName LastHeardLocation = FName("LastHeardLocation");

    // [BlinkHunter 전용]
    inline const FName IsStunned = FName("IsStunned");
    inline const FName IsBeingWatched = FName("IsBeingWatched");
}
```

> 🔎 **운영 팁**
>
> * 이 헤더의 문자열(`"TargetPlayer"`, `"IsBeingWatched"` 등)은 **반드시 블랙보드 에셋에 정의된 키 이름과 동일**해야 합니다.  
>   키를 추가/삭제할 때는 “블랙보드 에셋 ↔ 키 헤더”를 항상 같이 수정하는 규칙을 팀 코딩 컨벤션으로 잡아두면, 나중에 “쓰이지 않는 키”나 “에셋에는 있는데 코드에는 없는 키”가 쌓이지 않습니다.

***

### 2️⃣ **AI 컨트롤러에서의 사용**

이제 IDE의 자동 완성을 통해 안전하게 키에 접근할 수 있습니다.

```cpp
// MonsterAIController.cpp
#include "MonsterController/MonsterBlackboardKeys.h"

void AMonsterAIController::OnTargetDetected(APlayerCharacter* Player)
{
    if (Blackboard)
    {
        // 안전하고 명확한 사용
        Blackboard->SetValueAsObject(MonsterBBKeys::TargetPlayer, Player);
        Blackboard->SetValueAsVector(MonsterBBKeys::LastStimulusLocation, Player->GetActorLocation());
    }
}
```

* `MonsterBBKeys::TargetPlayer`처럼 **이름 공간 + 상수 FName**을 사용하면,  
  - 오타가 나면 컴파일 에러로 바로 잡을 수 있고,  
  - 키 목록을 한 파일에서 검색할 수 있어 유지보수성이 크게 올라갑니다.

***

#언리얼엔진 #최적화 #AI #Blackboard #리팩토링 #C++
