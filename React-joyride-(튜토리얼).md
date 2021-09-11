## 🚧 개요

- 사용한 라이브러리 : react-joyride ([공식 사이트](https://docs.react-joyride.com/))
- 각 유저가 가장 처음 어떤 페이지에 들어왔을 때만 튜토리얼을 보여주도록 설정
⇒ 유저가 튜토리얼을 봤는지 여부를 서버에 저장

## 📝 react-joyride 주요 개념

- run : boolean. 실행 여부를 의미한다.
- steps : 각 설명 단계들을 담은 배열 형태의 값이다.

```jsx
// steps 값 예시
const steps = [
	{
    target: ".make-room", // 가리킬 대상. className이나 id 등으로 지정할 수 있다.
    locale: { skip: <strong aria-label="skip">SKIP</strong> }, // 특정 기능에 대해 표현할 단어를 바꿀 수 있다.
    content: ( // 뭐라고 설명할 지 html 코드로 쓰면 된다. 가장 상위 element는 하나만!
      <div>
        <strong>[방 만들기]</strong>
        <br />팀 별 혹은 프로젝트 별로 방을 만들 수 있는 공간입니다. 다른 사람이
        만든 방에 초대코드로 입장도 할 수 있어요!
      </div>
    ),
    placement: "bottom", // 튜토리얼 박스 위치 지정. center는 body의 center가 된다.
    disableBeacon: true, // false로 하면 target에 빨간색 점이 나오고 눌러야 튜토리얼이 진행된다.
    disableScrolling: true, // 튜토리얼이 나왔을 때 스크롤이 되게 할 지 여부를 지정한다.
  },
]

```

## 👩🏻‍💻 코드

### user.js

`__loginCheck` 함수에서 **유저 정보를 가져올 때 tutorial을 봤는지 여부 값**도 가져오도록 변경
(true이면 보지 않은 상태 / false면 이미 본 상태)

```jsx
// user.js
...

const initialState = {
  isLogin: false,
  user: {
    email: null,
    nickname: null,
    userId: null,
    avatar: null,
    color: null,
  },
  tutorial: {
    roomlist: null,
    main: null,
    document: null,
    board: null,
    calendar: null,
    modal: null,
  },
};

...

```

### JoyrideContainer.jsx

튜토리얼 컴포넌트.

여러 페이지에서 반복해서 사용하기 위해 별도의 컴포넌트를 만들고 `props`로 `run, steps, page`(어떤 페이지인지)를 받아서 실행하도록 했습니다.

```jsx
// JoyrideContainer.jsx

const JoyrideContainer = ({ run, steps, page }) => {
  const dispatch = useDispatch();

	// Joyride의 상태에 따라 콜백함수를 실행시킬 수 있습니다.([참고페이지](<https://docs.react-joyride.com/callback>))
  const handleJoyrideCallback = useCallback(
    (data) => {
      const { status } = data;

			// Joyride가 finished되면(모든 튜토리얼을 봤거나 중간에 취소하거나 Skip한 경우)
			//서버에 해당 유저의 튜토리얼 상태 변경 요청
      if (status === "finished") {
        dispatch(__modifyTutorialStatus(page));
      }
    },
    [dispatch, page]
  );

	// 스타일 옵션
  const defaultOptions = {
    arrowColor: "#fff",
    backgroundColor: "#fff",
    beaconSize: 36,
    overlayColor: "rgba(0, 0, 0, 0.5)",
    primaryColor: "#f04",
    spotlightShadow: "0 0 15px rgba(0, 0, 0, 0.5)",
    textColor: "#333",
    width: undefined,
    zIndex: 100,
  };

  return (
    <Joyride
      continuous={true}
      run={run}
      steps={steps}
      styles={{ options: defaultOptions }}
      scrollToFirstStep={false}
      showProgress={true}
      showSkipButton={true}
      disableScrolling={true} // 스크롤을 막기 위한 몸부림1
      disableScrollParentFix={true} // 스크롤을 막기 위한 몸부림2
      callback={handleJoyrideCallback}
    />
  );
};

export default memo(JoyrideContainer);

```

<br />

### Main.jsx

```jsx
// Main.jsx
......

import JoyrideContainer from "../feature/tutorial/JoyrideContainer";
import { mainSteps } from "../feature/tutorial/tutorialSteps";

const Main = () => {

......

// Joyride(튜토리얼)
  const [isShowTutorial, setIsShowTutorial] = useState(false); // run여부

	// user.js의 tutorial['main'] 값이 true(아직 안 봄) + 아직 실행이 안된 상태 일 때 joyride 실행
  useEffect(() => {
    if (tutorial && tutorial["main"] === true && isShowTutorial === false) {
      setIsShowTutorial(true);
    }
  }, [tutorial]);

  return (
    <>
      <JoyrideContainer
        run={isShowTutorial}
        setRun={setIsShowTutorial}
        steps={mainSteps} // tutorialSteps라는 파일에 모든 steps들을 모아 놓음
        page="main"
      />
      <Container className="ws-main">
        <StatusSection />
        <Information />
        <MyTodos />
      </Container>
    </>
  );
}

```