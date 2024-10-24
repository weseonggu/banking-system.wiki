# ⚙️ ** [쓰기성능 향상] CQRS 패턴 **

---

은행은 하루에 수많은 거래가 생기고 은행 시스템은 거래에 대해 기록합니다.
그럼 많은 쓰기가 발생하고 중요한 정보이니 일관된 데이터와 과부하로 멈추지 않는 시스템을 설계해야 합니다.
쓰기 성능을 높이기 위한 생각한 내용입니다.

### 1. Redis를 사용한 쓰기 지연

메모리의 특징인 빠른 쓰기와 읽기를 사용하면 쓰기의 속도가 향상되고 한 번에 많은 양의 데이터를 순차적 io에 의해 읽기 속도 또한 개선될 수 있습니다. 하지만 레디스는 데이터의 소실에 위험성이 있어 데이터의 일관성을 위해 추가적인 WAL과 장애로 인한 데이터의 검증 절차가 필요하다고 판단했습니다.

### 2. Batch를 사용한 **Bulk Insert**

Kafka를 통해서 데이터를 한 번에 저장하면 DB에 부담이 줄일 수 있습니다. 하지만 실시간 성이 있어야 하는 은행 시스템 상에서는 적합한 방법이 아니라 판단했습니다.

---

### 3. CQRS 패턴

쓰기와 읽기의 DB를 분리하여 구현하는 CQRS의 특징 상 쓰기 DB를 RDB가 아닌 Nosql를 사용하여 빠른 쓰기 성능을 제공하는 DB로 변경할 수 있고 인덱스, 쿼리튜닝을 사용하여 쓰기 속도에 최적화할 수 있습니다.

또한 이벤트 소싱을 통해 읽기 DB에 일관성을 보장할 수 있고 DB락이나 분산락을 사용하여 동시성을 보장할 수 있습니다.

결론: CQRS 패턴이 실시간, 일관성, 동시성을 보장을 위해서 적합한 방법이라 생각했습니다. 

하지만 구현에 어려움이 있고 실패의 가능성이 있기 때문에 일반적인 방법으로 구현하고 성능을 테스트하고 시간이 되면 CQRS 패턴을 적용하기로 정했습니다.

# [공통 모듈] 멀티 모듈 구성

✨ **멀티 모듈 구성의 장점**

- [ ]  **코드 재사용성 증대**
    - 여러 마이크로서비스에서 공통적으로 사용하는 기능(예: 공통 유틸리티, 보안, 예외 처리 등)을 공통 모듈로 만들어 재사용할 수 있습니다.
    - 중복 코드를 최소화하고, 코드 유지 보수가 용이해집니다.
- [ ]  **일관된 코드 품질과 표준화 유지**
    - 공통 모듈에서 유틸리티, 예외 처리, 공통 인터페이스 등을 정의함으로써 프로젝트 전체에 일관성을 유지할 수 있습니다.
    - 특정 모듈이 변경될 경우, 영향을 받는 다른 서비스들도 빠르게 업데이트 할 수 있습니다.

🥑 **멀티 모듈 구성의 단점**

- [ ]  **복잡성 증가**
    - 모듈이 많아질수록 구성 관리와 의존성이 복잡해집니다.
    - 모듈 간 의존성을 잘못 설계하면 순환 의존성 문제가 발생할 수 있습니다.
- [ ]  **빌드 시간 증가**
    - 모든 모듈을 한꺼번에 빌드해야 하는 경우, 전체 빌드 시간이 길어질 수 있습니다.
    - 특히 의존성이 복잡할 경우, 빌드 과정에서 많은 시간이 소요될 수 있습니다.

**🥭 결론**

- [ ]  코드 재사용성과 중복 코드 최소화를 하는 것이 관리적 측면에서 유지 보수 등이 용이 할 것이라 생각하여 채택하게 되었습니다.
# [데이터 동시성] 동시성 문제 해결을 위한 분산락

## ❓ 동시성 문제란 무엇인가?

<aside>

💡  동시성 문제는 **여러 스레드나 프로세스가 동시에 동일한 자원에 접근하려고 할 때** 발생할 수 있는 문제입니다. 특히 데이터 무결성을 손상시키거나 예기치 않은 결과를 초래할 수 있습니다.    

</aside>

     👉  은행 시스템에서 보안만큼 중요한 것은 바로 안정성입니다. 금융 거래가 안정적으로 이루어지지 않는다면 사회, 경제적으로 엄청난 혼란을 야기할 것입니다. **동시성 문제**는 안정성과 직결됩니다. 아래 자료는 동시성 문제를 해결하기 위해 참고한 토스 뱅크 기술 블로그 글의 일부를 발췌한 내용입니다. 금융 거래 발생 시 나타날 수 있는 동시성 문제에 대해 잘 설명하고 있습니다.

<aside>

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/2d638d18-a7d7-44b1-bbdf-ba5649705bc0/image.png)

> 일단 적절하게 동시성 제어가 안되었을 때, 어떤 문제가 있을지 살펴볼까요? 

0.01초 사이에 Transaction1을 통해 이자를 받았고, Transaction2를 통해 입금을 받았다고 가정해보면, Transaction1에서는 현재 잔액 기준인 100원에 지금 이자 받기를 한 100원을 더해 200원으로 갱신을 할 거예요.

그리고 Transaction2에서는 Transaction1의 요청이 있었는지를 알 수 있는 방법이 없으므로, 처음에 조회한 100원의 잔액에 타행으로부터 입금받은 300원의 잔액을 더해 400원이라는 엉뚱한 금액으로 잔액을 갱신할 거예요.

이렇게 되면, 어떤 고객도 토스뱅크의 시스템을 신뢰하지 않겠죠.
> 
</aside>

     🧐 저희 조에서 예상한 동시성 문제에는 아래와 같습니다. 금융 거래 발생 시 얼마든지 나타날 수 있는 문제라 이를 해결하기 위해 많은 고민이 있었습니다.

- **이체 중인 계좌**: 한 트랜잭션에서 잔액을 이체하고 있는 동안, 다른 트랜잭션에서 동일한 계좌에 접근하여 잔액을 조회하거나 정보를 수정하면, 정확하지 않은 정보가 노출될 수 있습니다.
- **잔액 조회**: 이체가 완료되지 않은 상태에서 조회 요청이 들어오면 잘못된 잔액이 조회될 수 있습니다.

## ❓ 분산락이란?

<aside>

💡 **분산락(Distributed Lock)**은 **여러 시스템이나 서버 간에 동시성 문제를 해결하기 위해 사용되는 잠금 메커니즘**입니다. 이는 주로 분산 시스템에서 자원의 일관성을 보장하기 위해 사용되며, 여러 인스턴스 또는 서버가 동시에 자원에 접근하는 것을 방지하는 데 유용합니다.

</aside>

    👉  은행 서비스에 분산락 활용 예

- 은행 서비스에서는 이체, 출금, 계좌 정보 변경 등이 분산된 여러 인스턴스에서 발생할 수 있습니다. 이때, **동일한 계좌에 대해 여러 작업이 동시에 실행되지 않도록 분산락을 사용하여 하나의 트랜잭션이 완료될 때까지 다른 트랜잭션이 대기**하게 할 수 있습니다.

## ❓ 왜 분산락인가?

<aside>

**분산락 문제점**

   ✅  락 해제 실패

   ✅  DeadLock(교착상태)

   ✅  Split-Brain 문제

</aside>

    

      🗼  위에서 본 분산락의 단점에도 불구하고 동시성 문제를 해결하기 위해 분산락을 채택한 이유는 다음과 같습니다. 

- **분산 환경에서의 동시성 제어 :**  분산락은 여러 서버 인스턴스나 마이크로서비스에서 동일한 리소스에 접근할 때 발생할 수 있는 데이터 충돌을 막아줍니다.
- **데이터 일관성 보장** : 트랜잭션에서 정확한 일관성을 유지해야 하는 상황에서는 잠금 메커니즘이 매우 중요합니다. 분산락을 사용하면 여러 노드 간에 경쟁 조건 없이 트랜잭션이 처리되도록 보장할 수 있습니다.
- **트래픽 분산 및 확장성**: 고트래픽 환경에서의 확장성을 고려할 때, 단일 인스턴스에 의존하지 않고 여러 인스턴스가 락을 공유할 수 있는 구조를 통해 시스템의 확장성을 높일 수 있습니다. 분산락을 사용해 트래픽을 효율적으로 분산시키면서도 동시성을 제어하고자 했습니다.
- **락 관리의 중앙화 및 신뢰성**: Redis, ZooKeeper와 같은 분산락 관리 도구를 사용하면 락을 중앙에서 관리할 수 있습니다. 이는 각 서비스에서 개별적으로 락을 관리하는 복잡성을 줄여주고, 신뢰할 수 있는 방식으로 락을 획득하고 해제할 수 있도록 해줍니다.

## 🔽 실제 적용

<aside>

저희 조는 **Redisson**을 이용해 분산락을 적용했습니다. 

1️⃣ **Redis의 빠른 성능과 확장성** : Redisson은 Redis 위에 동작하는 라이브러리로, Redis의 빠른 성능을 기반으로 분산락을 구현할 수 있습니다.

2️⃣ **Redis의 고가용성 및 복구 기능 :** 락을 유지하거나 복구해야 할 경우에도 Redis가 그 기반을 제공하기 때문에 신뢰성 있는 락 메커니즘을 구현할 수 있다는 점에서 Redisson을 선택헸습니다.

**3️⃣ 분산 환경에서의 락 TTL(자동 만료 시간) :** Redisson은 락에 대한 TTL(Time To Live)을 설정할 수 있어, 데드락을 방지하는 데 매우 유용하며, 장시간 락을 유지할 수 없는 환경에서 안전하게 락을 관리할 수 있기 때문에 선택했을 가능성이 있습니다.

4️⃣ **Spring Boot와의 통합 용이성** : Redisson은 Spring Boot와 쉽게 통합할 수 있으며, Redisson-Spring Boot-Starter와 같은 라이브러리를 통해 간편하게 설정할 수 있습니다. 

</aside>

```java
@Slf4j
@Aspect
@Component
@RequiredArgsConstructor
public class RedissonLockAspect {

    private final RedissonClient redissonClient;

    @Around("@annotation(redissonLock)") // 락 점유시간, 락 획득 대기 시간 적용
    public Object handleRedissonLock(ProceedingJoinPoint joinPoint, RedissonLock redissonLock) throws Throwable {
        String[] lockKeys = redissonLock.value();
        RLock[] locks = new RLock[lockKeys.length];

        try {
            // 모든 락에 대해 획득 시도
            for (int i = 0; i < lockKeys.length; i++) {
                String lockKey = CustomSpringELParser.getDynamicValue(
                        ((MethodSignature) joinPoint.getSignature()).getParameterNames(),
                        joinPoint.getArgs(),
                        lockKeys[i]);
                locks[i] = redissonClient.getLock(lockKey);
                boolean lockAcquired = locks[i].tryLock(redissonLock.waitTime(), redissonLock.leaseTime(), TimeUnit.MILLISECONDS);
                if (!lockAcquired) {
                    throw new RuntimeException("Unable to acquire lock for: " + lockKey);
                }
                log.info("Lock acquired for {}", lockKey);
            }

            // 모든 락을 성공적으로 획득한 경우 비즈니스 로직 실행
            return joinPoint.proceed();
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new RuntimeException("Lock acquisition interrupted", e);
        } finally {
            // 모든 락 해제
            for (RLock lock : locks) {
                if (lock != null && lock.isHeldByCurrentThread()) {
                    log.info("Releasing lock");
                    lock.unlock();
                }
            }
        }
    }
}
```

```java
  // 입금 시 분산락을 적용했다.  
  @LogDataChange
    @RedissonLock(value = "#request.getAccountNumber()")  // accountNumber로 락 적용
    public SingleTransactionResponseDto createDeposit(DepositTransactionRequestDto request) {

        // 거래 상태 확인
        if(!request.getType().equals(TransactionType.DEPOSIT) && !request.getType().equals(TransactionType.SAVINGS_DEPOSIT)) {
            throw new GlobalCustomException(ErrorCode.INVALID_TRANSACTION_TYPE);
        }

        // 입금하려는 계좌 찾기
        Account account = accountRepository.findByAccountNumber(request.getAccountNumber())
                .filter(a -> !a.getIsDelete() && a.getStatus().equals(AccountStatus.ACTIVE))
                .orElseThrow(() -> new GlobalCustomException(ErrorCode.ACCOUNT_NOT_FOUND));

        // 입금 처리
        AccountTransactions depositTransaction = transactionalService.createDepositTransaction(account, request);
        transactionalService.updateDepositAccountBalance(account, request.getDepositAmount());
        return transactionsMapper.toDto(depositTransaction);
    }

```

# [인증/인가] 스프링 시큐리티 vs Gateway

MSA (Microservices Architecture) 환경에서 **모든 서비스마다 시큐리티 컨텍스트를 직접 설정하는 방법**과 **Gateway에서 모든 인증 및 인가를 처리하는 방법**은 각각의 장단점이 있습니다. 두 방법을 비교해보면 아래와 같습니다:

### 1. **각 서비스에서 시큐리티 컨텍스트를 설정하는 방법**

이 방법은 각 서비스가 독립적으로 인증 및 인가를 처리하게 하는 방식입니다.

**장점:**

- **독립성**: 각 서비스가 독립적으로 동작하므로, 서비스 간의 결합도가 낮습니다. 서비스가 독립적으로 배포되고 확장되기 용이합니다.
- **유연성**: 각 서비스가 인증/인가 로직을 커스터마이징할 수 있습니다. 서비스마다 다른 인증 정책을 적용할 수 있습니다.

**단점:**

- **복잡성 증가**: 모든 서비스마다 인증과 인가 로직을 구현해야 하기 때문에, 중복 코드가 생길 수 있고 관리가 복잡해질 수 있습니다.
- **성능 저하**: 각 서비스가 별도로 인증 요청을 처리하면서 추가적인 HTTP 요청이 발생할 수 있어 성능에 부담을 줄 수 있습니다. 특히 authclient를 통한 추가 HTTP 호출이 성능에 영향을 줄 수 있습니다.

### 2. **Gateway에서 모든 인증/인가 처리하는 방법**

Gateway가 모든 인증 및 인가를 처리하고, 내부 서비스들은 인증된 사용자 정보만을 활용하는 방식입니다.

**장점:**

- **단일 책임**: 인증 및 인가가 Gateway에서 한 번에 처리되므로, 인증 로직이 중앙집중화됩니다. 유지보수와 관리가 용이합니다.
- **성능 최적화**: 인증을 한 번만 처리하고 이후에는 서비스 간 HTTP 요청이 인증 과정 없이 진행되므로 성능상 이점이 있습니다. 특히 인증 관련 부하가 큰 대규모 시스템에서 유리합니다.
- **보안**: 인증/인가 로직이 한 곳에서 처리되므로, 일관된 보안 정책을 적용할 수 있습니다. 각 서비스에서 인증 로직을 구현할 필요가 없어 보안 취약점이 줄어듭니다.

**단점:**

- **의존성**: Gateway에 인증/인가 로직이 집중되기 때문에, Gateway에 장애가 발생하면 모든 서비스에 영향을 미칩니다.
- **확장성 한계**: 모든 인증 요청이 Gateway에 집중되기 때문에, 규모가 커지면 Gateway가 병목현상을 겪을 수 있습니다. 이를 방지하기 위해 Gateway를 확장하거나 부하 분산 전략을 추가로 도입해야 합니다.

### 어떤 방법이 많이 사용되고 좋은가?

- **많이 사용되는 방법**: 실무에서는 **Gateway에서 인증/인가를 처리하는 방식**이 더 많이 사용됩니다. 특히 규모가 큰 시스템에서는 보안, 성능, 관리 측면에서 중앙집중화된 인증 시스템이 더 효율적이기 때문입니다. API Gateway는 인증 외에도 로깅, 트래픽 관리, 라우팅, 부하 분산 등 다양한 역할을 할 수 있어 확장성 면에서도 유리합니다.
- **좋은 방법**: 일반적으로 **Gateway에서 인증/인가를 처리하는 방법**이 더 좋은 선택으로 간주됩니다. 이유는 다음과 같습니다:
    - 인증 로직이 중복되지 않으므로 **관리 용이성**이 높고, 코드 복잡도가 낮아집니다.
    - **성능 최적화**가 가능하며, 인증된 트래픽만 내부 서비스로 전달되므로 각 서비스가 부담을 덜게 됩니다.
    - 중앙집중화된 보안 정책을 유지할 수 있어 **보안 측면**에서도 이점이 큽니다.

**결론**: MSA 환경에서 **API Gateway를 사용한 인증/인가 처리**가 대부분의 경우 더 효율적이나 코드의 권한 설정 시 편리함으로 코드의 중복을 줄이고자 시큐리티를 사용하여 인증/인가 처리를 채택하였습니다.
# [실시간 데이터 처리] Kafka vs DB 변경 감지

## **Kafka vs DB 데이터 변경 감지 비교**

계좌 거래 데이터를 실시간으로 처리하기 위한 두 가지 옵션, **Kafka**와 **DB 트리거/리스너** 방식을 **MSA(Microservices Architecture)** 환경에서 비교했습니다.

---

### **1. Kafka를 통한 이벤트 전송**

Kafka는 **비동기 메시징 시스템**으로, 실시간 데이터 처리와 **확장성**이 뛰어나며, **MSA 환경**에서 특히 유용합니다. 여러 마이크로서비스 간 데이터 통신이 필요할 때 적합하며, 대규모 데이터를 처리하는 데 강점이 있습니다.

- **장점**:
    - **강력한 실시간 처리**: 거래 발생 시 즉각적인 비동기 전송 가능.
    - **확장성**: 데이터 양 증가에 유연하게 대응 가능.
    - **유연성**: 여러 서비스에서 동시에 데이터를 소비할 수 있음.
    - **MSA 적합성**: 여러 마이크로서비스 간 통신에 최적화된 솔루션.
- **단점**:
    - **복잡한 설정 및 운영**: Kafka 클러스터 관리 필요.
    - **종속성**: 메시지 브로커에 의존적.
    
    ---
    

### **2. DB 트리거 또는 리스너 방식**

DB 트리거나 리스너는 간단한 구조로, **단일 애플리케이션**에서의 실시간 데이터 변경 감지에 적합합니다. 하지만 MSA 환경에서 **확장성**과 **다중 서비스 통신**에 한계가 있습니다.

- **장점**:
    - **간단한 구현**: Kafka에 비해 설정 및 관리가 쉬움.
    - **종속성 없음**: 메시지 브로커에 의존하지 않음.
- **단점**:
    - **확장성 부족**: 대규모 트랜잭션 처리 시 성능 저하 가능.
    - **MSA 비적합**: 여러 서비스 간 통신에 한계가 있음.
    
    ---
    

### **결론**

현재 시스템은 **MSA 환경**에서 운영되며, **확장성**과 **비동기 처리**가 중요한 요구 사항입니다. Kafka는 이러한 요구를 충족할 수 있는 실시간 데이터 처리와 **다중 마이크로서비스 간 통신**을 지원하는 최적의 솔루션입니다. 이러한 이유로 **Kafka를 선택하여** 계좌 거래 데이터를 실시간으로 처리하기로 결정했습니다.

# [대용량 데이터 처리] Spring Batch
❓ Spring Batch란 무엇인가?
💡  Spring Batch는 대용량 데이터 처리 작업을 위한 프레임워크로, 데이터의 일괄 처리(batch processing)에 중점을 둔 스프링 프로젝트입니다.
     👉   Spring Batch는 복잡한 대량 처리를 효율적으로 수행할 수 있도록 도와주며, 트랜잭션 관리, 로깅/추적, 재시도, 스킵, 병렬 처리 등과 같은 기능들을 제공합니다. 주로 금융, 전자상거래, 보험, 제조업 등의 대규모 데이터 처리 환경에서 사용되기 때문에 이번 프로젝트에 적용해보기 좋은 기술이라고 판단하였습니다.
📍 주요 개념
Job: Batch 작업의 최상위 수준. Job은 여러 Step을 포함하며, JobLauncher를 통해 실행됩니다.

Step: Job의 구성 요소로, 각 Step은 독립적인 실행 단위입니다. 데이터를 읽고 처리한 뒤 저장하는 단계를 포함할 수 있습니다.

ItemReader: 데이터를 읽는 역할을 합니다. 파일, 데이터베이스, 메시지 큐 등 다양한 소스로부터 데이터를 읽어들일 수 있습니다.

ItemProcessor: 읽어들인 데이터를 가공하는 역할을 합니다. 데이터 검증, 변환, 필터링 등의 작업을 수행할 수 있습니다.

ItemWriter: 처리된 데이터를 저장하는 역할을 합니다. 데이터베이스, 파일, 메시지 큐 등에 결과를 저장할 수 있습니다.

Chunk Processing: 데이터를 청크 단위로 처리하는 방식입니다. 일정량의 데이터를 읽고 처리한 후 한 번에 저장하는 방식으로, 효율성을 극대화할 수 있습니다.



     ➡️ 저희 조에서 Spring Batch로 작업할 내역은 다음과 같습니다. 

정기적으로 고객의 계좌 잔고와 거래 기록을 검증하는 작업
자동 이체 일괄 처리



🥊 Spring Batch  VS  Kafka
💡 Kafka 역시 실시간으로 데이터를 처리하고 이벤트를 관리할 수 있습니다. 대용량 데이터 처리가 가능하기 때문에 Batch와 Kafka 중 어떤 기술을 적용할 지 고민이 됐습니다. 
❓ 왜 Spring Batch인가?


      🗼  최종적으로 Spring Batch를 채택한 이유는 다음과 같습니다. 
1️⃣  배치 처리의 적합성
   스프링 배치는 정기적이고 일괄적인 작업(batch jobs)을 처리하는 데 특화되어 있습니다. 만약 특정 시간에 대규모 데이터를 한 번에 처리해야 하는 경우나 일정한 주기로 반복해서 데이터를 처리해야 하는 경우에는 스프링 배치가 더 적합하다고 판단하였습니다.
 2️⃣  복잡한 트랜잭션 관리
   스프링 배치는 트랜잭션 관리에 강력한 기능을 제공합니다. 대규모 데이터 처리 중에 실패한 작업을 롤백하거나 중간에 오류가 발생한 데이터를 처리하는 과정에서 재시도 메커니즘, 건너뛰기(skip), 체크포인트(checkpoint) 등의 기능을 쉽게 설정할 수 있습니다.
  Kafka는 메시지 브로커로서 이벤트 기반 메시징에 최적화되어 있으며, 트랜잭션 관리가 필요 없는 실시간 스트리밍 데이터를 다룰 때 더 적합하다고 판단해 스프링 배치를 택하였습니다.
3️⃣  데이터 변환 및 검증
  스프링 배치에서는 ItemReader, ItemProcessor, ItemWriter를 통해 데이터를 읽고 처리한 후 저장하는 흐름을 쉽게 구성할 수 있습니다. 각 단계를 세밀하게 구성할 수 있어서 데이터를 변환하고 검증하는 작업이 필요한 경우 유리하기 때문에 선택하였습니다.
4️⃣  스케줄링 작업
  스프링 배치는 스케줄링을 내장하고 있어 정해진 시간에 배치 작업을 쉽게 실행할 수 있습니다. 대규모 데이터를 매일, 매주, 매월 등 특정 시간에 자동으로 처리해야 하는 경우에는 이 기능이 매우 유용하기 때문에 선택하였습니다.
5️⃣  데이터 처리량과 실시간 요구 사항
  스프링 배치는 실시간성이 요구되지 않는 작업에 적합합니다. 즉, 데이터를 실시간으로 처리할 필요 없이 일정 시간 동안 축적된 데이터를 한꺼번에 처리하는 경우에 더 적합합니다.
  Kafka는 실시간 데이터 스트리밍에 최적화되어 있어 이벤트 발생 즉시 처리가 필요한 경우에는 더 적합합니다. 그러나 실시간 처리 요구 사항이 없고, 배치로 처리하는 것이 더 효율적인 경우에는 스프링 배치를 선택하는 것이 맞다고 판단하였습니다.
 🔽 실제 적용
@Slf4j
@Configuration
public class FirstBatchJob {

    private final JobRepository jobRepository;
    private final PlatformTransactionManager platformManager;
    private final TransactionsRepository transactionsRepository;
    private final AccountRepository accountRepository;
    private final FirstBatchWriterRepository firstBatchWriterRepository;


    public FirstBatchJob(
            JobRepository jobRepository,
            @Qualifier("batchTransactionManager") PlatformTransactionManager platformManager,
            TransactionsRepository transactionsRepository,
            AccountRepository accountRepository,
            FirstBatchWriterRepository firstBatchWriterRepository) {
        this.jobRepository = jobRepository;
        this.platformManager = platformManager;
        this.transactionsRepository = transactionsRepository;
        this.accountRepository = accountRepository;
        this.firstBatchWriterRepository = firstBatchWriterRepository;
    }

    /** 모든 계좌 잔액과 각 계좌의 전체 거래 내역 비교
     *  1. 모든 계좌 아이디와 계좌 잔액을 읽어온다.
     *  2. 모든 계좌 거래 내역을 계좌 아이디별로 입금액, 출금액을 읽어온다.
     *  3. 모든 계좌에 대해 특정 계좌 잔액과 그 계좌의 거래 내역 합산을 비교한다.
     */
    @Bean
    public Job balanceVerificationJob(Step step1) {
        return new JobBuilder("balanceVerificationJob", jobRepository)
                .start(step1)
                .build();
    }

    @Bean
    public Step step1() {
        return new StepBuilder("step1", jobRepository)
                .<Account, FirstBatchWriter> chunk(10, platformManager)
                .reader(accountReader())
                .processor(accountProcessor())
                .writer(accountWriter())
                .build();
    }

    /** JPA 기반으로 Item을 읽을 때 사용
     *  1. 모든 계좌 아이디와 계좌 잔액을 읽어온다.
     */
    @Bean
    public RepositoryItemReader<Account> accountReader() {
        return new RepositoryItemReaderBuilder<Account>()
                .name("accountReader")
                .repository(accountRepository)  // 거래 데이터를 읽어옴
                .methodName("findAllAccountIdAndBalance")  // JPA 메서드를 통해 데이터를 읽음
                .pageSize(10)  // 페이징 크기 설정
                .sorts(Collections.singletonMap("accountId", Sort.Direction.ASC))  // 정렬 기준 설정
                .build();
    }
    
   
    // 거래 데이터를 처리하는 로직
    @Bean
    public ItemProcessor<Account, FirstBatchWriter> accountProcessor() {
        return account -> {

            // 현재 계좌 잔액
            BigDecimal currentBalance = account.getBalance();

            // 해당 계좌 아이디의 모든 거래 내역 불러오기
            List<FirstBatchTransactionsDto> transactions = transactionsRepository.findByAccountId(account.getAccountId());

            // 모든 입금액
            BigDecimal totalDeposit = transactions.stream()
                    .map(FirstBatchTransactionsDto::getDepositAmount)
                    .reduce(BigDecimal.ZERO, BigDecimal::add);

            // 모든 출금액
            BigDecimal totalWithdrawal = transactions.stream()
                    .map(FirstBatchTransactionsDto::getWithdrawalAmount)
                    .reduce(BigDecimal.ZERO, BigDecimal::add);

            // 입금액에서 출금액 제외
            BigDecimal calculatedBalance = totalDeposit.subtract(totalWithdrawal);

            // 계좌 잔액과 calculatedBalance 비교
            boolean isBalanceMatching = calculatedBalance.compareTo(currentBalance) == 0;

            // FirstBatchWriter 엔티티로 반환 (id는 자동 생성되므로 제외)
            return new FirstBatchWriter(null, account.getAccountId(), currentBalance, calculatedBalance, isBalanceMatching);
        };
    }


    @Bean
    public RepositoryItemWriter<FirstBatchWriter> accountWriter() {
        return new RepositoryItemWriterBuilder<FirstBatchWriter>()
                .repository(firstBatchWriterRepository)  // 처리된 결과를 저장할 때 새로운 엔티티 사용
                .methodName("save")
                .build();
    }
}
