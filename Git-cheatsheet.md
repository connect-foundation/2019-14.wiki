## Fork한 repository를 최신화하기

```
// original repo를 upstream으로 등록해두면됩니다.
git remote add upstream https://github.com/connect-foundation/2019-14
```

ref[1]: [fork한 repository를 최신화하기](https://json.postype.com/post/210431)

## Rebase를 통해 불필요한 Merge를 줄이기

develop브랜치에 feature브랜치에 구현해둔 commit을 올리고 싶다.
```
// feature브랜치를 develop에 합친다.
////////////////////////////////////////////////
// (prev)
// ----A------>(develop)
//     |
//     --------------B------C---->(feature)
////////////////////////////////////////////////
// (after)
// ----A------>(develop)---B---C--->(feature)
////////////////////////////////////////////////
git checkout feature
git rebase develop

// 이 후에 rebase때문에 conflict가 발생할 수 있다.
// 그렇다면 conflict를 해결한 후에 git rebase --continue로 conflict를 계속 해결해가면된다.

// develop을 feature이 있는 위치로 합쳐서 최신화한다.
// ----A------>---B---C--->(feature, develop)
git checkout develop
git merge feature
```