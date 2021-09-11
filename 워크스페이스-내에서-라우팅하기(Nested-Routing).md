## 📝 고민

협업돼지 사이트는 크게 **①방에 들어가기 전 ②방에 들어간 후** 두 가지로 나눌 수 있습니다.

**① 방에 들어가기 전** 페이지들의 라우팅은 아래와 같습니다.

```jsx
// Router.js
......

const Router = () => {
  return (
    <Switch>
      <Route path="/" component={Intro} exact />
      <Route path="/login" component={Login} exact />
      <Route path="/register" component={Register} exact />
      <Route path="/roomlist" component={RoomList} exact />
      <Route
        path="/workspace/:roomId/board"
        component={Board}
        exact
      />
      <Route path="/workspace/:roomId" component={Workspace} />
      <Redirect from="*" to="/" />
    </Switch>
  );
};

export default Router;
```

하지만 **② 방에 들어간 후** 페이지는 Workspace라는 페이지 안에 종속되어 있는 일부 컴포넌트만 변화하고, Workspace의 header와 채팅 sidebar는 일부 컴포넌트가 바뀌는 것과 상관없이 존재합니다.

이 때 컴포넌트만 바꿔치기 하는 것은 어렵지 않지만 **url도 당연히 바꿔주어야 했습니다**. (헤더의 메인, 문서, 보드, 일정 탭으로 페이지 이동)

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/54916b3a-7625-42ae-9e43-61913dc38656/nestedRouting.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210911%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210911T065634Z&X-Amz-Expires=86400&X-Amz-Signature=928929dd4683b991a92485228c9bb76ecaaa6e6a7fc9508c2cad86325a9247f5&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22nestedRouting.PNG.png%22" />

<br />

### 🚀 해결 방안

⇒ **Nested Routing(중첩 라우팅)**을 하면 된다!

Workspace 안에서 한 번 더 Routing을 해주면 App 컴포넌트에서 Workspace를 렌더링 한 후 하위 Routing된 컴포넌트를 추가로 렌더해준다. 

```jsx
import { useRouteMatch, Switch, Link } from "react-router-dom"

const Workspace = () => {
  let { path, url } = useRouteMatch();
  
  // ex) /workspace/:id 에서 Workspace컴포넌트를 렌더하기로 되어있었다는 전제
  // 현재의 :id는 1이라고 가정	
  console.log(path); // /workspace/:id
  console.log(url); // /workspace/1

  return (
    <>
      <div>
        <Link to={`${url}`}>메인</Link>
	<Link to={`${url/page/:pageId}`}>페이지</Link>
      </div>
      <div>
        <Switch>
          <Route path={path} component={Main} exact/>
          <Route path={`${path}/page/:pageId`} component={Page} exact/>
        </Switch>
        </div>
    </>
  )
}

```