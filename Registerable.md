# API Reference - TheWorld_CSharpize.api.Registry
## Registerable
### 형식
클래스([System.Object](https://docs.microsoft.com/ko-kr/dotnet/api/system.object?view=netcore-3.0) 상속)
### 설명
게임 레지스트리(전역)에 등록할 수 있는 클래스입니다.
### 필드
private [string](https://docs.microsoft.com/ko-kr/dotnet/api/system.string?view=netcore-3.0) registryName
- 레지스트리에 등록될 이름입니다.\

private [RegistryType](RegistryType) registryType
- 레지스트리에 등록된 형식입니다.\
### 메소드
public [RegistryType](RegistryType) getRegistryType()
- 레지스트리에 등록된 형식을 반환합니다.\

public [void](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/builtin-types/void) setRegistryName([string](https://docs.microsoft.com/ko-kr/dotnet/api/system.string?view=netcore-3.0) _n)
- 레지스트리에 등록된 이름을 _n으로 변경합니다.\

public [void](https://docs.microsoft.com/ko-kr/dotnet/csharp/language-reference/builtin-types/void) setRegistryType([RegistryType](RegistryType) _n)
- 레지스트리에 등록된 형식을 변경합니다.