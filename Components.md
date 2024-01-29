


User Documentation
The User component is a React component responsible for managing user authentication and rendering the appropriate authentication form (Login or Signup).

Props
currUser: (Required) A state variable representing the current user.
setCurrUser: (Required) A function to update the currUser state variable.
show: A state variable to toggle between the Login and Signup forms.
setShow: A function to update the show state variable.

`import User from './User';

// Usage within another component
const App = () => {
  const [currUser, setCurrUser] = useState(null);

  return (
    <div>
      <User currUser={currUser} setCurrUser={setCurrUser} />
      {/* Other components in your app */}
    </div>
  );
};
`