bcrypt는 윈도우에서 컴파일할때 nmake라고 비주얼 스튜디오의 make 프로그램을 필요로한다.
비주얼 스튜디오를 깔고 cmd를 열고 이렇게 한다.

```
cmd /K "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" x64 8.1
```

그리고 cmd에서 mix deps.get mix deps.compile을 해준다.