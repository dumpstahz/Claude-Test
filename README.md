# React Native 앱 개발 가이드

## 📱 프로젝트 개요

본 저장소는 2개의 React Native 기반 모바일 애플리케이션을 관리합니다. 이 문서는 신규 화면 프론트엔드 개발을 위한 종합 가이드입니다.

## 🛠 기술 스택

- **Framework**: React Native
- **언어**: TypeScript / JavaScript
- **상태 관리**: Redux / MobX / Recoil (프로젝트별 상이)
- **네비게이션**: React Navigation
- **스타일링**: StyleSheet / Styled Components
- **HTTP 클라이언트**: Axios
- **빌드 도구**: Metro Bundler
- **패키지 관리자**: npm / yarn

## 🚀 시작하기

### 필수 요구사항

개발을 시작하기 전에 다음 도구들을 설치해야 합니다:

#### 공통
- **Node.js**: v16.x 이상
- **npm** 또는 **yarn**: 최신 버전
- **Git**: 버전 관리

#### iOS 개발 (macOS 전용)
- **Xcode**: 최신 버전
- **CocoaPods**: `sudo gem install cocoapods`
- **iOS Simulator**

#### Android 개발
- **Android Studio**: 최신 버전
- **JDK**: 11 이상
- **Android SDK**
- **Android Emulator** 또는 실제 디바이스

### 개발 환경 설정

#### 1. 저장소 클론

```bash
git clone <repository-url>
cd <project-directory>
```

#### 2. 의존성 설치

```bash
# npm 사용 시
npm install

# yarn 사용 시
yarn install
```

#### 3. iOS 의존성 설치 (macOS만 해당)

```bash
cd ios
pod install
cd ..
```

#### 4. 개발 서버 실행

```bash
# Metro bundler 시작
npm start
# 또는
yarn start
```

#### 5. 앱 실행

**iOS:**
```bash
npm run ios
# 또는
yarn ios

# 특정 디바이스 지정
npm run ios -- --simulator="iPhone 14 Pro"
```

**Android:**
```bash
npm run android
# 또는
yarn android
```

## 📁 프로젝트 구조

```
project-root/
├── src/
│   ├── components/          # 재사용 가능한 컴포넌트
│   │   ├── common/         # 공통 컴포넌트 (Button, Input 등)
│   │   └── specific/       # 특정 기능 컴포넌트
│   ├── screens/            # 화면 컴포넌트
│   │   ├── Home/
│   │   ├── Profile/
│   │   └── Settings/
│   ├── navigation/         # 네비게이션 설정
│   ├── store/             # 상태 관리 (Redux/MobX)
│   │   ├── actions/
│   │   ├── reducers/
│   │   └── store.js
│   ├── services/          # API 서비스
│   │   └── api.js
│   ├── utils/             # 유틸리티 함수
│   ├── hooks/             # 커스텀 훅
│   ├── constants/         # 상수 정의
│   ├── assets/            # 이미지, 폰트 등
│   │   ├── images/
│   │   └── fonts/
│   ├── styles/            # 공통 스타일
│   │   ├── colors.js
│   │   ├── typography.js
│   │   └── spacing.js
│   └── types/             # TypeScript 타입 정의
├── android/               # Android 네이티브 코드
├── ios/                   # iOS 네이티브 코드
├── __tests__/            # 테스트 파일
├── .env                  # 환경 변수
├── package.json
└── tsconfig.json
```

## 💻 신규 화면 개발 가이드

### 1. 화면 생성 프로세스

#### Step 1: 화면 디렉토리 생성

```bash
src/screens/NewFeature/
├── index.tsx              # 메인 화면 컴포넌트
├── styles.ts             # 스타일 정의
├── components/           # 화면 전용 컴포넌트
│   └── CustomWidget.tsx
└── hooks/                # 화면 전용 훅
    └── useNewFeature.ts
```

#### Step 2: 화면 컴포넌트 작성

```typescript
// src/screens/NewFeature/index.tsx
import React from 'react';
import { View, Text, SafeAreaView } from 'react-native';
import { styles } from './styles';

const NewFeatureScreen = ({ navigation, route }) => {
  // 로직 구현

  return (
    <SafeAreaView style={styles.container}>
      <View style={styles.content}>
        <Text style={styles.title}>새로운 화면</Text>
        {/* UI 구현 */}
      </View>
    </SafeAreaView>
  );
};

export default NewFeatureScreen;
```

#### Step 3: 스타일 정의

```typescript
// src/screens/NewFeature/styles.ts
import { StyleSheet } from 'react-native';
import { colors, spacing, typography } from '../../styles';

export const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: colors.background,
  },
  content: {
    flex: 1,
    padding: spacing.medium,
  },
  title: {
    ...typography.h1,
    color: colors.text.primary,
    marginBottom: spacing.large,
  },
});
```

#### Step 4: 네비게이션 등록

```typescript
// src/navigation/MainNavigator.tsx
import NewFeatureScreen from '../screens/NewFeature';

const Stack = createStackNavigator();

export const MainNavigator = () => {
  return (
    <Stack.Navigator>
      {/* 기존 화면들 */}
      <Stack.Screen
        name="NewFeature"
        component={NewFeatureScreen}
        options={{ title: '새로운 기능' }}
      />
    </Stack.Navigator>
  );
};
```

#### Step 5: API 연동 (필요 시)

```typescript
// src/services/newFeatureApi.ts
import api from './api';

export const newFeatureApi = {
  fetchData: async () => {
    const response = await api.get('/new-feature/data');
    return response.data;
  },

  submitData: async (data) => {
    const response = await api.post('/new-feature/submit', data);
    return response.data;
  },
};
```

### 2. 컴포넌트 개발 원칙

#### 재사용 가능한 컴포넌트 예시

```typescript
// src/components/common/Button.tsx
import React from 'react';
import { TouchableOpacity, Text, ActivityIndicator } from 'react-native';

interface ButtonProps {
  title: string;
  onPress: () => void;
  variant?: 'primary' | 'secondary';
  disabled?: boolean;
  loading?: boolean;
}

export const Button: React.FC<ButtonProps> = ({
  title,
  onPress,
  variant = 'primary',
  disabled = false,
  loading = false,
}) => {
  return (
    <TouchableOpacity
      style={[
        styles.button,
        styles[variant],
        disabled && styles.disabled,
      ]}
      onPress={onPress}
      disabled={disabled || loading}
    >
      {loading ? (
        <ActivityIndicator color="#fff" />
      ) : (
        <Text style={styles.text}>{title}</Text>
      )}
    </TouchableOpacity>
  );
};
```

### 3. 상태 관리

#### Redux 사용 예시

```typescript
// src/store/actions/newFeatureActions.ts
export const FETCH_DATA_REQUEST = 'FETCH_DATA_REQUEST';
export const FETCH_DATA_SUCCESS = 'FETCH_DATA_SUCCESS';
export const FETCH_DATA_FAILURE = 'FETCH_DATA_FAILURE';

export const fetchData = () => async (dispatch) => {
  dispatch({ type: FETCH_DATA_REQUEST });
  try {
    const data = await newFeatureApi.fetchData();
    dispatch({ type: FETCH_DATA_SUCCESS, payload: data });
  } catch (error) {
    dispatch({ type: FETCH_DATA_FAILURE, payload: error.message });
  }
};
```

#### 커스텀 훅 사용 예시

```typescript
// src/hooks/useNewFeature.ts
import { useState, useEffect } from 'react';
import { newFeatureApi } from '../services/newFeatureApi';

export const useNewFeature = () => {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const fetchData = async () => {
    setLoading(true);
    try {
      const result = await newFeatureApi.fetchData();
      setData(result);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchData();
  }, []);

  return { data, loading, error, refetch: fetchData };
};
```

## 📋 코딩 컨벤션

### 명명 규칙

- **컴포넌트**: PascalCase (예: `UserProfile.tsx`)
- **함수/변수**: camelCase (예: `handleSubmit`, `userData`)
- **상수**: UPPER_SNAKE_CASE (예: `API_BASE_URL`)
- **파일명**: 컴포넌트는 PascalCase, 그 외는 camelCase

### TypeScript 사용 권장

```typescript
// 좋은 예
interface User {
  id: number;
  name: string;
  email: string;
}

const UserCard: React.FC<{ user: User }> = ({ user }) => {
  // 구현
};

// 피할 것
const UserCard = ({ user }) => {  // 타입 정의 없음
  // 구현
};
```

### 스타일 가이드

1. **StyleSheet 사용**: inline 스타일보다 StyleSheet.create 사용
2. **색상 상수화**: 하드코딩된 색상 값 대신 상수 사용
3. **반응형 디자인**: 다양한 화면 크기 고려
4. **접근성**: accessibility props 활용

```typescript
// 좋은 예
import { colors } from '../../styles/colors';

const styles = StyleSheet.create({
  container: {
    backgroundColor: colors.background,
    padding: spacing.medium,
  },
});

// 피할 것
const styles = StyleSheet.create({
  container: {
    backgroundColor: '#ffffff',  // 하드코딩
    padding: 16,                 // 매직 넘버
  },
});
```

## 🧪 테스트

### 단위 테스트 작성

```typescript
// __tests__/components/Button.test.tsx
import React from 'react';
import { render, fireEvent } from '@testing-library/react-native';
import { Button } from '../../src/components/common/Button';

describe('Button', () => {
  it('renders correctly', () => {
    const { getByText } = render(
      <Button title="Click me" onPress={() => {}} />
    );
    expect(getByText('Click me')).toBeTruthy();
  });

  it('calls onPress when clicked', () => {
    const onPress = jest.fn();
    const { getByText } = render(
      <Button title="Click me" onPress={onPress} />
    );
    fireEvent.press(getByText('Click me'));
    expect(onPress).toHaveBeenCalled();
  });
});
```

### 테스트 실행

```bash
# 모든 테스트 실행
npm test

# watch 모드로 테스트
npm test -- --watch

# 커버리지 확인
npm test -- --coverage
```

## 🔧 디버깅

### React Native Debugger

1. React Native Debugger 설치
2. 앱에서 Developer Menu 열기 (iOS: Cmd+D, Android: Cmd+M)
3. "Debug" 선택

### Flipper 사용

```bash
# Flipper 설치
brew install --cask flipper

# Flipper 실행 후 앱 연결
```

### 로그 확인

```bash
# iOS 로그
npx react-native log-ios

# Android 로그
npx react-native log-android
```

## 📦 빌드 및 배포

### iOS 빌드

```bash
# 개발 빌드
cd ios
xcodebuild -workspace YourApp.xcworkspace -scheme YourApp -configuration Debug

# 프로덕션 빌드
xcodebuild -workspace YourApp.xcworkspace -scheme YourApp -configuration Release
```

### Android 빌드

```bash
# 개발 빌드
cd android
./gradlew assembleDebug

# 프로덕션 빌드 (APK)
./gradlew assembleRelease

# AAB 파일 생성 (Play Store)
./gradlew bundleRelease
```

## 🔐 환경 변수 관리

`.env` 파일을 사용하여 환경별 설정을 관리합니다:

```bash
# .env.development
API_BASE_URL=https://dev-api.example.com
DEBUG_MODE=true

# .env.production
API_BASE_URL=https://api.example.com
DEBUG_MODE=false
```

코드에서 사용:

```typescript
import Config from 'react-native-config';

const API_URL = Config.API_BASE_URL;
```

## 🐛 트러블슈팅

### 일반적인 문제 해결

#### 1. Metro Bundler 이슈

```bash
# 캐시 클리어
npx react-native start --reset-cache
```

#### 2. iOS 빌드 실패

```bash
# CocoaPods 재설치
cd ios
pod deintegrate
pod install
cd ..
```

#### 3. Android 빌드 실패

```bash
# Gradle 캐시 클리어
cd android
./gradlew clean
cd ..
```

#### 4. 의존성 충돌

```bash
# node_modules 재설치
rm -rf node_modules
npm install
# 또는
yarn install
```

## 📚 참고 자료

- [React Native 공식 문서](https://reactnative.dev/docs/getting-started)
- [React Navigation](https://reactnavigation.org/docs/getting-started)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [React Hooks](https://react.dev/reference/react)

## 👥 기여 가이드

### 브랜치 전략

- `main`: 프로덕션 브랜치
- `develop`: 개발 브랜치
- `feature/*`: 새 기능 개발
- `bugfix/*`: 버그 수정
- `hotfix/*`: 긴급 수정

### 커밋 메시지 규칙

```
feat: 새로운 기능 추가
fix: 버그 수정
refactor: 코드 리팩토링
style: 코드 포맷팅, 세미콜론 누락 등
docs: 문서 수정
test: 테스트 코드 추가/수정
chore: 빌드 설정, 패키지 매니저 수정
```

예시:
```
feat: 사용자 프로필 화면 추가
fix: 로그인 시 세션 만료 오류 수정
refactor: API 서비스 모듈 구조 개선
```

## 🔄 업데이트 로그

주요 업데이트 사항은 [CHANGELOG.md](./CHANGELOG.md)를 참고하세요.

## 📞 문의 및 지원

- 이슈 등록: GitHub Issues
- 기술 지원: [이메일 또는 슬랙 채널]

---

**Happy Coding! 🚀**
