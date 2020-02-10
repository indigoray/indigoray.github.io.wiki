# Content Test1




## State등록.
Function을 만들어서 등록하기만 하면 된다. 해당 State가 끝나면 NextState()를 호출하면 다음 State로 넘어가게 되어 있다. 대부분의 경우 Tool의 생성자에서 AddState를 호출하면 될 것이다.
```
# !C#

            AddState(GetFirstPoint);
            AddState(GetSecondPoint);
```



[[Home]]