## 서론
react-redux 라이브러리를 사용하면 문제 없음.
하지만 현실적으로 도입이 불가능한 경우가 있음.
- 방대한 양의 리팩터링을 경험없어서 점진적으로 리팩터링 하는 플랜이 안생길때.
- 도구 경험이 없을때.
- 기능 개발에 바쁠때(일정에 쫒길때)
이 상황에서 성능 이슈 발생하면 해결책.

Context API 만 사용하기로 협의한 상태에서 해결책.

## 내용
1. `useState` 대신 `useObserver`를 생성
1. `setState`했던 부분은 `notify`로 전파
1. `state`를 사용했던 부분은 `observe`로 상태 전파 받은 뒤 내부의 `useState`를 변경

#### useObserver
```ts
import { useCallback, useMemo } from "react";

export type Observer<T> = (payload: T) => void;
export type Observe<T> = (observer: Observer<T>) => () => void;

export const useObserver = <T>() => {
  const observers: Set<Observer<T>> = useMemo(() => new Set(), []);
  const observe = useCallback((observer: Observer<T>) => {
    observers.add(observer);

    return () => {
      observers.delete(observer);
    };
  }, []);
  const notify = useCallback((payload: T) => {
    observers.forEach((observer) => observer(payload));
  }, []);

  return {
    observe,
    notify,
  };
};
```

#### 상태전파 우선순위 조정 기능 추가
- Context API 단점을 보완하기 위해 만듬
```ts
import { useCallback, useMemo, startTransition } from "react";

export type Observer<T> = (payload: T) => void;
export type Observe<T> = (observer: Observer<T>) => () => void;

export const useObserver = <T>() => {
  const observers: Set<Observer<T>> = useMemo(() => new Set(), []);
  const priorityObservers: Set<Observer<T>> = useMemo(() => new Set(), []);

  const observe = useCallback((observer: Observer<T>) => {
    observers.add(observer);

    return () => {
      observers.delete(observer);
    };
  }, []);
  const observePriority = useCallback((observer: Observer<T>) => {
    priorityObservers.add(observer);

    return () => {
      priorityObservers.delete(observer);
    };
  }, []);

  const notify = useCallback((payload: T) => {
    priorityObservers.forEach((observer) => {
      observer(payload);
    });

    observers.forEach((observer) => {
      startTransition(() => {
        observer(payload);
      });
    });
  }, []);

  return {
    observe,
    observePriority,
    notify,
  };
};
```

#### useObserverState
```ts
type UseObserverStateProps<T, U> = {
  observe: Observe<T>;
  mapper: (state: T) => U;
  deps?: unknown[];
  initState?: T;
};
export const useObserverState = <T, U>({
  observe,
  mapper,
  deps,
  initState,
}: UseObserverStateProps<T, U>) => {
  const [state, setState] = useState<U>();

  useLayoutEffect(() => {
    if (initState) {
      setState(mapper(initState));
    }
    return observe((state) => {
      setState(mapper(state));
    });
  }, deps);

  return state;
};
```

### 사용 코드
#### Context API 정의 부분
```ts
export type TMyContext = {
  initState: State;
  dispatch: React.Dispatch<Action>;
  observe: Observe<State>;
  observePriority: Observe<State>;
};

const MyContext = createContext<TMyContext | null>(null);

function MyContextProvider(
  params: Partial<Pick<TMyContext, "initState">> & {
    children: React.ReactNode;
  },
) {
  const { observe, observePriority, notify } = useObserver<State>();
  const stateRef = useRef(initialState);
  const dispatch = (action: Action) => {
    stateRef.current = reducer(stateRef.current, action);
    notify(stateRef.current);
  };

  return (
    <MyContext.Provider
      value={{
        initState: stateRef.current,
        dispatch,
        observe,
        observePriority,
      }}
    >
      {params.children}
    </MyContext.Provider>
  );
}
```

#### Context API 사용 부분
```ts
const Posts = () => {
  const { initState, observe } = useMyContext();
  const posts = useObserverState({
    initState,
    observe,
    mapper: (state) => {
      return state.posts;
    }
  });
  
  return (
    <div>
      {posts.map((post) => <div>{post}</div>)}
    </div>
  )
};
```