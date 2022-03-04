# React Advance Topics

## Higher Order Function

Original Component and on top added Spinner Effect

```js
import React from 'react';
import { connect } from 'react-redux';
import { createStructuredSelector } from 'reselect';

import CollectionPreview from '../collection-preview/collection-preview.component';

import { selectCollectionsForPreview } from '../../redux/shop/shop.selectors';
import { CollectionsOverviewContainer } from './collections-overview.styles';

const CollectionsOverview = ({ collections }) => (
  <CollectionsOverviewContainer>
    {collections.map(({ id, ...otherCollectionProps }) => (
      <CollectionPreview key={id} {...otherCollectionProps} />
    ))}
  </CollectionsOverviewContainer>
);

const mapStateToProps = createStructuredSelector({
  collections: selectCollectionsForPreview
});

export default connect(mapStateToProps)(CollectionsOverview);

```

```js
import React from 'react';

import { SpinnerContainer, SpinnerOverlay } from './with-spinner.styles';

const WithSpinner = WrappedComponent => {
  const Spinner = ({ isLoading, ...otherProps }) => {
    return isLoading ? (
      <SpinnerOverlay>
        <SpinnerContainer />
      </SpinnerOverlay>
    ) : (
      <WrappedComponent {...otherProps} />
    );
  };
  return Spinner;
};

export default WithSpinner;

```


```js
const CollectionsOverviewWithSpinner = WithSpinner(CollectionsOverview);

        <Route
          exact
          path={`${match.path}`}
          render={props => (
            <CollectionsOverviewWithSpinner isLoading={loading} {...props} />
          )}
        />
```


## React Sagas

refer to project lesson-30

need to use generator in which yield keyword is used for async call and effect management in Sagas

load saga function

```js
import createSagaMiddleware from 'redux-saga';
sagaMiddleware.run(rootSaga);
```

load sub saga function
```js
export default function* rootSaga() {
  yield all([call(shopSagas), call(userSagas), call(cartSagas)]);
}
```

write sagas function, takeLatest will monitor the action fired and execute the function

use put to dispatch action

async call is handled in sagas function

```js
import { takeLatest, put, all, call } from 'redux-saga/effects';
import UserActionTypes from './user.types';

export function* onSignUpSuccess() {
  yield takeLatest(UserActionTypes.SIGN_UP_SUCCESS, signInAfterSignUp);
}

export function* signInAfterSignUp({ payload: { user, additionalData } }) {
  yield getSnapshotFromUserAuth(user, additionalData);
}

export function* getSnapshotFromUserAuth(userAuth, additionalData) {
  try {
    const userRef = yield call(
      createUserProfileDocument,
      userAuth,
      additionalData
    );
    const userSnapshot = yield userRef.get();
    yield put(signInSuccess({ id: userSnapshot.id, ...userSnapshot.data() }));
  } catch (error) {
    yield put(signInFailure(error));
  }
}

```

## use hook and effect

use hook in functional components to set state

```js
const UseStateExample = () => {
  const [name, setName] = useState('Yihua');
  const [address, setAddress] = useState('Amsterdam');

  return (
    <Card>
      <h1> {name} </h1>
      <h1> {address} </h1>
      <button onClick={() => setName('Andrei')}>Set Name to Andrei</button>
      <button onClick={() => setAddress('Canada')}>Set Address</button>
    </Card>
  );
};
```

use effect to trigger function when component change or first time rendering

```js
const UseEffectExample = () => {
  const [user, setUser] = useState(null);
  const [searchQuery, setSearchQuery] = useState('Bret');

  useEffect(() => {
    const fetchFunc = async () => {
      const response = await fetch(
        `https://jsonplaceholder.typicode.com/users?username=${searchQuery}`
      );
      const resJson = await response.json();
      setUser(resJson[0]);
    };

    fetchFunc();
  }, [searchQuery]);

// [searchQuery] array is used to trigger the effect function when the searchQuery state change, empty array [] means to trigger one time at the beginning of rendering


```

## use redux-hook

no more connect function, mapStateToProps, mapDispatchToProps

just use useSelector to get the redux store state and use useDispatch to get the dispatch function

refer to : https://medium.com/enjoy-life-enjoy-coding/react-redux-%E5%B0%8F%E5%AD%A9%E5%AD%90%E6%89%8D%E5%81%9A%E9%81%B8%E6%93%87-hooks-%E5%92%8C-redux-%E6%88%91%E5%85%A8%E9%83%BD%E8%A6%81-1fdd226f5d99

refer to redux hook project

https://github.com/quantificial/crwn-hooks

useEffect , call after dom re-render

useLayoutEffect, call before dom re-render

useRef, create a ref to the dom render element, such as div

```js
import { useLayoutEffect, useEffect, useRef } from 'react';

import './styles.css';

export const UseLayoutEffectExample = () => {
  const ourDiv = useRef();

  useEffect(() => {
    console.log('useEffect');
  }, [ourDiv]);

  useLayoutEffect(() => {
    console.log('useLayoutEffect');
    ourDiv.current.style.backgroundColor = 'red';
  }, [ourDiv]);

  return (
    <div id='my-div' ref={ourDiv}>
      useLayoutEffect vs useEffect
    </div>
  );
};

```

