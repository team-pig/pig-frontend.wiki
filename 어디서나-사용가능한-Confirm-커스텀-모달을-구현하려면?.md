## 어디서나 사용가능한 Confirm 커스텀 모달을 구현하려면?
### window.confirm() 기능은 그대로!
- 구현 계획 : window.confirm()처럼 확인 누르면 true, 취소 누르면 false를 반환하는 커스텀이 가능한 Confirm Modal 만들기
- 구현 방법 : promise와 callback 이용하여 true, false를 받은 이후 액션 실행하도록 만들기

```javascript
// Confirm
...

  // 확인 클릭 시 실행, true를 반환
  const onConfirm = (e) => {
    e.stopPropagation();
    closeConfirm(show);
    resolveCallback(true);
  };

  // window.confirm()의 확인, 취소 기능 구현을 위해
  // Promise 사용하여 true, false 값 받은 이후 액션 실행
  const confirm = (show, msg) => {
    dispatch(__confirm(show, msg));
    return new Promise((res, rej) => {
      resolveCallback = res;
    });
  };
...

```

```javascript
// ConfirmModal

const ConfirmModal = ({ msg }) => {
  const { onConfirm, onCancel } = Confirm();

  return (
    <>
      <ModalContainer>
        <ModalOverlay onClick={onCancel}>
          <ModalContent>
            <Desc>{msg}</Desc>
            <BtnSet>
              <LeftBtn>
                <Button _onClick={onConfirm}>확인</Button>
              </LeftBtn>
              <RightBtn>
                <Button shape="green-outline" _onClick={onCancel}>
                  취소
                </Button>
              </RightBtn>
            </BtnSet>
          </ModalContent>
        </ModalOverlay>
      </ModalContainer>
    </>
  );
};
```

```javascript
// DropDown, 실제 사용
...

// Confirm 컴포넌트에서 confirm 가져오기
  // confirm(모달 열고, true, false 값 받기, promise사용해서 true, false 값 받은 뒤에 행동하도록 하는 역할)
  const {confirm} = Confirm();
  const showConfirm = async (show, msg) => {
    const isConfirmed = await confirm(show, msg);

    if(isConfirmed && isMaster) {
      dispatch(__deleteRoom(roomId));
    }else if(isConfirmed && !isMaster){
      dispatch(__exitRoom(roomId));
    }else{
      console.log("취소");
    }
  }

```