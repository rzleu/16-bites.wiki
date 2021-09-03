## `/`
```jsx 
<NavBar />
  - <Tabs />
  - <SignOut /> (if signed-in)
```

## `/login`
```jsx
<Login />
```

## `/signup`
```jsx
<SignUp />
```

## `/:id`
```jsx
<UserProfile />
  - <Feed />
  - <Follow />
````

## `/users/:userId`
```jsx
<Profile />
  - <Feed />
  - <Follow />
````
     
## `/manage/upload`
```jsx
 <PhotoUpload />
  - <DetailForm />
```

## `/photos/:id`
```jsx
<PhotoDisplay />
  - <Like />
  - <Comment />
```

## `/photos/:id/manage`
```jsx
<PhotoManage />
```

