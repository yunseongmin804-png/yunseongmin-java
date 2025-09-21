1️⃣ for 문

정의: 반복 횟수가 정해진 반복문

예:

for (int i = 0; i < 5; i++) {
    System.out.println(i);
}


특징: 초기값 → 조건 → 증감 순서로 반복

2️⃣ while 문

정의: 조건식이 참인 동안 반복 실행

예:

int i = 0;
while (i < 5) {
    System.out.println(i);
    i++;
}

3️⃣ do-while 문

정의: 반드시 한 번은 실행 후 조건 검사 반복

예:

int i = 0;
do {
    System.out.println(i);
    i++;
} while (i < 5);


특징: 조건 검사보다 먼저 실행

4️⃣ break 문

정의: 반복문 또는 switch 문을 즉시 종료

예:

for (int i = 0; i < 10; i++) {
    if (i == 5) break;
    System.out.println(i);
}

5️⃣ continue 문

정의: 현재 반복만 건너뛰고 다음 반복으로 이동

예:

for (int i = 0; i < 5; i++) {
    if (i == 2) continue;
    System.out.println(i); // 2는 출력되지 않음
}


💡 요약

for → 반복 횟수 정해진 반복

while → 조건식이 참인 동안 반복

do-while → 최소 한 번 실행 후 조건 검사

break → 반복문/스위치 즉시 종료

continue → 현재 반복 건너뛰고 다음 반복