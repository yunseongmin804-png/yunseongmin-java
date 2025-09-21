1️⃣ if 문

정의: 조건식이 참(true)일 때 코드 블록 실행

예:

int num = 10;
if (num > 5) {
    System.out.println("5보다 큽니다.");
}

2️⃣ if-else 문

정의: 조건식이 참이면 if 블록, 거짓이면 else 블록 실행

예:

int num = 3;
if (num > 5) {
    System.out.println("5보다 큽니다.");
} else {
    System.out.println("5 이하입니다.");
}

3️⃣ if-else if-else 문

정의: 여러 조건을 순차적으로 검사

예:

int num = 7;
if (num > 10) {
    System.out.println("10보다 큽니다.");
} else if (num > 5) {
    System.out.println("5보다 큽니다.");
} else {
    System.out.println("5 이하입니다.");
}

4️⃣ switch 문

정의: 변수 값에 따라 여러 경우(case)를 선택 실행

예:

int day = 3;
switch (day) {
    case 1:
        System.out.println("월요일");
        break;
    case 2:
        System.out.println("화요일");
        break;
    case 3:
        System.out.println("수요일");
        break;
    default:
        System.out.println("잘못된 입력");
}


특징: 값이 일치하는 case 실행 후 break 사용으로 종료

💡 요약
~
if → 조건 참일 때 실행

if-else → 참/거짓 구분 실행

if-else if-else → 여러 조건 순차 검사

switch → 변수 값에 따라 여러 case 선택 실행~~