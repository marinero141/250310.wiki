1. 기본 구조
c
복사

#include <stdio.h> // 라이브러리 포함

int main() { // main 함수 - 프로그램의 시작점
    // 코드 작성
    return 0; // 프로그램 종료
}
2. 변수 선언
C언어에서 변수를 사용하기 전에 반드시 선언해야 합니다.
변수는 타입을 지정하여 선언합니다.
c
복사
int a;    // 정수형 변수 a 선언
float b;  // 실수형 변수 b 선언
char c;   // 문자형 변수 c 선언
3. 자료형
C언어에서 기본적으로 제공하는 자료형은 다음과 같습니다:
int : 정수형
float : 단정도 실수형
double : 배정도 실수형
char : 문자형
void : 반환값이 없는 함수의 타입
c
복사
int x = 10;     // 정수형 변수 선언 및 초기화
float y = 3.14; // 실수형 변수 선언 및 초기화
char z = 'A';   // 문자형 변수 선언 및 초기화
4. 입력과 출력
출력: printf() 함수
입력: scanf() 함수
c
복사
int num;
printf("Enter a number: ");  // 출력
scanf("%d", &num);           // 입력
5. 연산자
C언어에서 자주 사용하는 연산자는 다음과 같습니다:

산술 연산자: +, -, *, /, %
비교 연산자: ==, !=, <, >, <=, >=
논리 연산자: && (AND), || (OR), ! (NOT)
대입 연산자: =, +=, -=, *=, /=
c
복사
int a = 5, b = 3;
int sum = a + b; // 산술 연산자
int isEqual = (a == b); // 비교 연산자
int result = (a > b) && (b < 10); // 논리 연산자
6. 조건문 (if, else, switch)
if문: 조건이 참일 경우 특정 코드를 실행
else문: if문 조건이 거짓일 때 실행
switch문: 여러 조건 중 하나를 선택
c
복사
// if문 예시
if (a > b) {
    printf("a is greater than b");
} else {
    printf("a is not greater than b");
}

// switch문 예시
switch (a) {
    case 1:
        printf("a is 1");
        break;
    case 2:
        printf("a is 2");
        break;
    default:
        printf("a is not 1 or 2");
}
7. 반복문 (for, while, do-while)
for문: 반복 횟수가 정해져 있을 때 사용
while문: 조건이 참일 동안 반복
do-while문: 최소 한 번은 실행되는 반복문
c
복사
// for문 예시
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}

// while문 예시
int i = 0;
while (i < 5) {
    printf("%d\n", i);
    i++;
}

// do-while문 예시
int i = 0;
do {
    printf("%d\n", i);
    i++;
} while (i < 5);
8. 배열
배열은 같은 타입의 데이터를 여러 개 저장할 수 있는 자료구조입니다.

c
복사
int arr[5] = {1, 2, 3, 4, 5};  // 크기가 5인 배열 선언 및 초기화
printf("%d", arr[0]);           // 배열의 첫 번째 값 출력
9. 포인터
포인터는 다른 변수의 주소를 저장하는 변수입니다.

c
복사
int x = 10;
int *p = &x;   // 포인터 p는 x의 주소를 저장
printf("%d", *p);  // 포인터 p가 가리키는 값 출력 (x의 값)
10. 함수
C언어에서 함수는 특정 작업을 수행하는 코드 블록입니다.

c
복사
int add(int a, int b) {  // 함수 선언
    return a + b;
}

int main() {
    int result = add(3, 4);  // 함수 호출
    printf("Sum: %d", result);
    return 0;
}
11. 구조체 (struct)
구조체는 여러 데이터 타입을 하나의 데이터로 묶을 수 있습니다.

c
복사
struct Person {
    char name[50];
    int age;
};

int main() {
    struct Person p1 = {"Alice", 30};  // 구조체 변수 선언 및 초기화
    printf("Name: %s, Age: %d", p1.name, p1.age);
    return 0;
}
12. 파일 입출력
C언어에서 파일 입출력을 다룰 때는 FILE 포인터와 여러 함수들이 사용됩니다.

c
복사
#include <stdio.h>

int main() {
    FILE *f = fopen("test.txt", "w");  // 파일 열기 (쓰기 모드)
    if (f == NULL) {
        printf("Error opening file");
        return 1;
    }
    fprintf(f, "Hello, World!");  // 파일에 출력
    fclose(f);  // 파일 닫기
    return 0;
}
13. 동적 메모리 할당
C언어에서 동적 메모리 할당은 malloc(), calloc(), realloc(), free() 함수를 사용합니다.

c
복사
int *arr = (int *)malloc(5 * sizeof(int));  // 메모리 할당
if (arr == NULL) {
    printf("Memory allocation failed");
    return 1;
}
free(arr);  // 메모리 해제
14. 주석
주석은 코드에 대한 설명을 추가하는 방법입니다.

한 줄 주석: //
여러 줄 주석: /* */
c
복사
// 이 부분은 한 줄 주석입니다.

/* 이 부분은
   여러 줄 주석입니다. */
