# User Component

The User component is a React component responsible for managing user authentication and rendering the appropriate authentication form (Login or Signup).

## Props
- `currUser`: (Required) A state variable representing the current user.
- `setCurrUser`: (Required) A function to update the `currUser` state variable.
- `show`: A state variable to toggle between the Login and Signup forms.
- `setShow`: A function to update the `show` state variable.

```jsx
import User from './User';

// Usage within another component
const App = () => {
  const [currUser, setCurrUser] = useState(null);

  return (
    <div>
      <User currUser={currUser} setCurrUser={setCurrUser} />
      {/* Other components in your app */}
    </div>
  );
}
StartButton Component
The StartButton component is a React component that renders a button, which, when clicked, uses the useNavigate hook from 'react-router-dom' to navigate to the "/navbar/home" route.

Props
The StartButton component doesn't accept any props.
jsx
Copy code
import React from 'react';
import StartButton from './StartButton';

// Usage within another component
const YourComponent = () => {
  return (
    <div>
      {/* Other components or content */}
      <StartButton />
      {/* Other components or content */}
    </div>
  );
}
NuevaMeta Component
The NuevaMeta component is a React component responsible for handling the creation of a new goal. It includes a form where the user can input the goal's name, and various validations are applied to ensure the input is within specified constraints.

Props
nombreUsuario: (Required) The name of the user.
setNombreUsuario: (Required) A function to update the nombreUsuario state.
meta: (Required) The state representing the input value for the goal.
setMeta: (Required) A function to update the meta state.
isValidMeta: (Required) A state variable to track the validity of the goal input.
setIsValidMeta: (Required) A function to update the isValidMeta state.
jsx
Copy code
import React, { useState } from 'react';
import NuevaMeta from './NuevaMeta';

// Usage within another component
const YourComponent = () => {
  const [nombreUsuario, setNombreUsuario] = useState('');
  const [meta, setMeta] = useState('');
  const [isValidMeta, setIsValidMeta] = useState(false);

  return (
    <div>
      {/* Other components or content */}
      <NuevaMeta
        nombreUsuario={nombreUsuario}
        setNombreUsuario={setNombreUsuario}
        meta={meta}
        setMeta={setMeta}
        isValidMeta={isValidMeta}
        setIsValidMeta={setIsValidMeta}
      />
      {/* Other components or content */}
    </div>
  );
}
ListadoTareas Component
The ListadoTareas component is a React component responsible for rendering a list of tasks. It receives an array of tasks (tareas), allows for the editing of tasks, and provides a mechanism to delete tasks.

Props
tareas: (Required) An array representing the list of tasks to be displayed.
setTareaEditar: (Required) A function to set the task that needs to be edited.
eliminarTarea: (Required) A function to delete a task.
jsx
Copy code
import React, { useState } from 'react';
import ListadoTareas from './ListadoTareas';

// Usage within another component
const YourComponent = () => {
  const [tareas, setTareas] = useState([]); // Initialize with your tasks array
  const [tareaEditar, setTareaEditar] = useState(null);

  const eliminarTarea = (id) => {
    // Implement logic to delete a task by its id
    // Update the state accordingly using setTareas
  };

  return (
    <div>
      {/* Other components or content */}
      <ListadoTareas
        tareas={tareas}
        setTareaEditar={setTareaEditar}
        eliminarTarea={eliminarTarea}
      />
      {/* Other components or content */}
    </div>
  );
}
Exit Component
The Exit component is a React component that renders a button allowing users to navigate back to the home page. The navigation is handled using the useNavigate hook from 'react-router-dom'.

Props
The Exit component doesn't accept any props.
jsx
Copy code
import React from 'react';
import Exit from './Exit';

// Usage within another component
const YourComponent = () => {
  return (
    <div>
      {/* Other components or content */}
      <Exit />
      {/* Other components or content */}
    </div>
  );
}