# ESLint, Prettier 적용하기

# ESLint와 Prettier는 무엇인가?

## ESLint

`💡 자바스크립트 코드에서 발견되는 문제시되는 패턴들을 식별하기 위한 정적 코드 분석 도구이다.`

위키백과에서는 다음과 같은 정의를 하고 있습니다. 한 마디로 코드를 분석해 문법적인 오류나 안티 패턴을 찾아주고 일관된 코드 스타일로 작성하도록 도와줍니다. 

ESLint의 규칙들은 구성이 가능하며, 사용자가 지정한 규칙들을 정의하고 로드할 수 있습니다. ESLint는 스타일 가이드를 좀 더 편리하게 적용하기 위해 사용하기도 하는데, `Airbnb Style Guide`, `Google Style Guide`가 그 대표적인 예입니다.

또한, 현행 ECMA 스크립트 표준과 차기 표준 초안의 실험적인 문법을 지원하며, JSX나 Typescript를 이용한 코드 또한 플러그인 또는 트랜스파일러가 사용될 때 처리가 가능합니다.

### JSLint, JSHint, ESLint
- JSLint
    - 거의 최초의 Javscript 구문 검사기
    - 규칙이 매우 엄격함
- JSHint
    - Javascript 코드의 오류 및 잠재적인 문제를 감지하는 커뮤니티 기반 도구
    - JSLint의 엄격한 규칙을 느슨하게 설정할 수 있게 함
- ESLint
    - JSLint, JSHint의 코드 품질 및 코딩 스타일에 대한 추가 규칙 기능 부족
    - 모든 규칙을 구성할 수 있고, 런타임에 추가 규칙을 정의하거나 로드할 수 있게 함

### ESLint는 왜 사용할까?

Javascript는 동적이고 느슨한 형식의 언어이므로 특히 개발자 오류가 발생하기 쉽다. ESLint를 사용하면 코딩 표준에 대한 지침을 추가하고, 이러한 오류를 최소화할 수 있다. 개발자는 자신만의 스타일이 있기 때문에, 다양한 스타일링 기술을 사용하면 코드베이스가 이상하고, 오류가 발생하기 쉽고, 취약해 보일 수 있다.

---

## Prettier

`💡 다양한 프로그래밍 언어를 지원하는 코드 포맷터이다.`

코드 포맷터란 개발자가 작성한 코드를 정해진 코딩 스타일을 따르도록 변환해주는 도구를 말하며, Prettier는 이러한 코드 포맷터 중 거의 표준이 되어 가고 있는 자바스크립트 라이브러리 입니다.

Prettier는 모든 원본 스타일을 제거하고 JS를 AST로 구문 분석하고 AST를 예쁘게 인쇄하여 일관성을 보장합니다.

### Prettier는 왜 사용할까?

1. 스타일 가이드 작성 및 적용
    1. 스타일에 대한 모든 진행 중인 논쟁을 중단
2. 새로 유입된 사람에게 도움
    1. 초보자의 구문 실수를 방지할 수 있다.
3. 코드 작성
    1. 시간과 에너지를 절약한다.
    2. 인자, 옵션 등 여러 줄로 나누는 것이 효과적이다.
4. 쉬운 채택
    1. 오버헤드가 적다.
    2. 대부분 버그가 없다.
    3. 빠르다.
    4. 전체 코드 기반을 한 번에 포맷할 수 있다.
5. 기존 코드베이스 정리
    1. 균일하고 읽기 쉽게 정리한다.

---

# ESLint, Prettier 적용하기

### ESLint 설치

```bash
npm install eslint --save-dev
```

### eslint-plugin-react-native 설치

```bash
npm install eslint-plugin-react-native --save-dev
```

### .eslintrc.json 생성

```json
{
    "env": {
        "browser": true, 
        "es6": true, 
        "node": true
    }, 
    "extends": [
        "airbnb",
        "airbnb/hooks",
        "eslint:recommended", 
        "plugin:prettier/recommended", 
        "plugin:react/recommended", 
        "prettier",
        "prettier/react"
    ], 
    "parserOptions": { 
        "ecmaFeatures": { 
            "jsx": true 
        },
        "ecmaVersion": 6,
        "sourceType": "module"
    },  
    "plugins": [
        "prettier", 
        "react",
        "react-native"
    ], 
    "rules": { 
        "prettier/prettier": [ 
            "error", 
            {}, 
            { "usePrettierrc": false } 
        ]
    }
}
```

### ESLint VS Code extension 설치

![image](https://user-images.githubusercontent.com/44386047/192447534-bf3832e7-5e75-429b-9e42-9b0d0980e74c.png)

### VS Code 설정

settings.json에서 다음 추가하기

```json
{
    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": true
    }
}
```

### Prettier 설치

```bash
npm install prettier --save-dev
```

### eslint-config-prettier 설치

eslint와 prettier를 함께 사용하는 경우 불필요하거나 충돌 위험이 있는 eslint 설정을 해제하는 모듈

```bash
npm install eslint-config-prettier --save-dev
```

### .prettierrc.json 생성

```json
{
    "arrowParens": "always",
    "bracketSpacing": true,
    "jsxBracketSameLine": false,
    "jsxSingleQuote": false,
    "quoteProps": "as-needed",
    "singleQuote": true,
    "semi": true,
    "printWidth": 100,
    "useTabs": false,
    "tabWidth": 2,
    "trailingComma": "es5"
}
```

### Prettier VS Code extension 설치

![image](https://user-images.githubusercontent.com/44386047/192447598-86f13f3f-066e-4d69-9a9e-9c64b6d6d497.png)

### VS Code 설정

```JSON
{
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.formatOnSave": true
}
```