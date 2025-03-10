1. 기본 구조
C 언어 프로그램은 기본적으로 main() 함수에서 시작합니다.

c
```
#include <stdio.h>  // 헤더 파일 포함

int main() {        // main 함수 시작
    // 코드 작성
    return 0;       // 종료 코드 반환
}
```
2. 주석 (Comments)
한 줄 주석: // 뒤에 오는 내용은 한 줄 주석입니다.
여러 줄 주석: /*로 시작하고 */로 끝나는 부분은 여러 줄 주석입니다.
c
```
// 한 줄 주석
/*
   여러 줄 주석
*/
```
3. 변수 선언
C 언어에서 변수는 사용할 전에 반드시 선언해야 합니다.

c
int a = 10;        // 정수형 변수 a 선언 및 초기화
float b = 3.14f;    // 실수형 변수 b 선언 및 초기화
char c = 'A';      // 문자형 변수 c 선언 및 초기화
4. 입력과 출력
printf(): 콘솔에 출력하는 함수
scanf(): 콘솔에서 입력을 받는 함수
c
```
#include <stdio.h>

int main() {
    int num;
    printf("Enter a number: ");  // 출력
    scanf("%d", &num);           // 입력
    printf("You entered: %d", num);  // 출력
    return 0;
}
```
5. 조건문 (if, else, else if)
c
```
int num = 10;

if (num > 0) {
    printf("Positive number\n");
} else if (num == 0) {
    printf("Zero\n");
} else {
    printf("Negative number\n");
}
```
6. 반복문 (for, while, do-while)
for: 반복 횟수가 정해져 있을 때
while: 조건에 맞을 때 반복
do-while: 조건을 마지막에 확인하며 반복
c
```
// for문
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}
```
```
// while문
int j = 0;
while (j < 5) {
    printf("%d\n", j);
    j++;
}
```
```
// do-while문
int k = 0;
do {
    printf("%d\n", k);
    k++;
} while (k < 5);
```
7. 배열 (Array)
배열은 같은 타입의 데이터를 여러 개 저장할 수 있는 자료형입니다.

c
```
int arr[5] = {1, 2, 3, 4, 5};  // 정수형 배열 선언 및 초기화
printf("%d\n", arr[0]);         // 배열의 첫 번째 요소 출력
```
8. 포인터 (Pointer)
포인터는 메모리 주소를 저장하는 변수입니다.

c
```
int num = 10;
int *ptr = &num;  // num의 주소를 ptr에 저장
printf("%d\n", *ptr);  // ptr이 가리키는 값을 출력 (10)
```
9. 함수 (Function)
함수는 특정 작업을 수행하는 코드 블록입니다. C 언어에서 함수는 선언 후 호출할 수 있습니다.

c
```
#include <stdio.h>

void greet() {
    printf("Hello, World!\n");
}

int add(int a, int b) {
    return a + b;
}
```
```
int main() {
    greet();  // 함수 호출
    int sum = add(3, 4);  // 함수 호출
    printf("Sum: %d\n", sum);
    return 0;
}
```
10. 구조체 (Structure)
구조체는 서로 다른 자료형들을 묶어 하나의 데이터 구조를 만드는 방법입니다.

c
```
struct Person {
    char name[50];
    int age;
};

int main() {
    struct Person person1 = {"Alice", 30};
    printf("Name: %s, Age: %d\n", person1.name, person1.age);
    return 0;
}
```
11. 파일 입출력 (File I/O)
파일을 읽고 쓰는 방법입니다.

c
```
#include <stdio.h>

int main() {
    FILE *fp = fopen("test.txt", "w");  // 파일 열기 (쓰기 모드)
    if (fp != NULL) {
        fprintf(fp, "Hello, File!\n");  // 파일에 쓰기
        fclose(fp);  // 파일 닫기
    }

    fp = fopen("test.txt", "r");  // 파일 열기 (읽기 모드)
    if (fp != NULL) {
        char buffer[100];
        fgets(buffer, 100, fp);  // 파일에서 한 줄 읽기
        printf("File content: %s\n", buffer);
        fclose(fp);
    }

    return 0;
}
```
12. 메모리 동적 할당 (malloc, free)
동적으로 메모리를 할당하고 해제하는 방법입니다.

c
```
#include <stdlib.h>

int main() {
    int *arr = (int *)malloc(5 * sizeof(int));  // 메모리 할당
    if (arr != NULL) {
        for (int i = 0; i < 5; i++) {
            arr[i] = i + 1;  // 값 저장
        }
        free(arr);  // 메모리 해제
    }
    return 0;
}
```
13. 기타 중요한 문법
상수 (Const): 변경할 수 없는 값을 저장하는 변수
c
```
const int MAX = 100;
typedef: 타입에 별명을 주는 키워드
c
복사
typedef unsigned int uint;
uint num = 10;
```