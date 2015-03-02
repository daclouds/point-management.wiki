# Vending Machine

- 동전의 단위는 10, 50, 100, 500 이다.
- 지폐는 1,000원만 고려한다.
- 음료수를 선택하고 돈을 넣으면 잔돈이 나온다.
- 잔돈은 큰 단위의 동전을 먼저 반환한다.

    ex) 1000원 -> 400원 500, 100
             -x-> 400원 -> 500, 50, 50 (x)

- 1000원 입력
- 400원 짜리 음료수 선택
    - 잔 돈이 600원이 나오는지..
    - //잔 돈은 500원과 100원 각각 하나씩 나오는지..

ex)
````java
int[] expectedResult = new int[] { 116800,  116800  };
int[] result = new GraphixMask().sortedAreas(rectangles);
assertArrayEquals(expectedResult, result);
```

- optional
    - 400원이 제대로 입력되었는지..

ex)

```
verify(mockedList).add("item");
verify(mockedList, times(1)).add("item");
```

- 자랑, https://gist.github.com/TheGreatCho/f62995a54e310701b518
    - 현주 https://gist.github.com/TheGreatCho/2c0e73e017325f05cebc
- 중근, https://github.com/SKP-EngEdu/VendingMachine/tree/master/src/main/java/com/skp/bm
    - 중근 https://github.com/SKP-EngEdu/VendingMachine/tree/master/src/test/java/com/skp/bm
- 현주, https://gist.github.com/johyunju/821e996f222c55a0c464
    - 덕 https://gist.github.com/johyunju/7f95aa82c5da41bc6203
- 덕, https://github.com/ChoDuk/VendingMachine
    - 자랑 https://github.com/ChoDuk/JarangVendingMachine.git

- 추가 Spec
    - 넣은 금액보다 음료수가 비쌀 경우 "잔돈이 부족합니다." 오류 처리
    - 잔돈 개수 확인
    - optional) 
        - 입력이 제대로 되었는지 확인, 
        - 음료수가 제대로 선택되었는지 확인