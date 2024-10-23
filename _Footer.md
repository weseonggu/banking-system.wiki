# [쓰기성능 향상] CQRS 패턴

은행은 하루에 수많은 거래가 생기고 은행 시스템은 거래에 대해 기록합니다.
그럼 많은 쓰기가 발생하고 중요한 정보이니 일관된 데이터와 과부하로 멈추지 않는 시스템을 설계해야 합니다.
쓰기 성능을 높이기 위한 생각한 내용입니다.

### 1. Redis를 사용한 쓰기 지연

메모리의 특징인 빠른 쓰기와 읽기를 사용하면 쓰기의 속도가 향상되고 한 번에 많은 양의 데이터를 순차적 io에 의해 읽기 속도 또한 개선될 수 있습니다. 하지만 레디스는 데이터의 소실에 위험성이 있어 데이터의 일관성을 위해 추가적인 WAL과 장애로 인한 데이터의 검증 절차가 필요하다고 판단했습니다.

### 2. Batch를 사용한 **Bulk Insert**

Kafka를 통해서 데이터를 한 번에 저장하면 DB에 부담이 줄일 수 있습니다. 하지만 실시간 성이 있어야 하는 은행 시스템 상에서는 적합한 방법이 아니라 판단했습니다.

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