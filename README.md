# Lab 12 — Post Explorer

CS-301L: State, Reusable Components and External API

## Requirements

- Node.js and npm
- A modern web browser
- Internet connection for JSONPlaceholder

## How to run

1. Open this folder in VS Code.
2. Run `npm install`.
3. Copy `.env.example` to `.env`.
4. Run `npm run dev`.
5. Open the local URL shown by Vite.
6. Run `npm run build` to create a production build.

The API base URL is configured in `.env` using `VITE_API_URL`.

## Component tree

```text
App
├── TaskManager
│   ├── Card
│   ├── SearchInput
│   ├── ButtonGroup
│   └── Button
├── PostsPage
│   ├── useFetch
│   ├── Card
│   ├── SearchInput
│   ├── ButtonGroup
│   ├── Accordion
│   │   └── AccordionItem
│   │       └── PostItem
│   │           ├── Card
│   │           ├── Spinner
│   │           └── ErrorMessage
│   └── Button
└── UsersPage
    ├── useFetch
    └── UserCard
        └── Card
```

## Reusable component props

| Component | Prop | Type | Default | Purpose |
|---|---|---|---|---|
| Button | variant | string | primary | primary, secondary or danger style |
| Button | size | string | md | sm or md size |
| Button | children | ReactNode | required | Button content |
| Button | ...rest | object | — | Passes onClick, disabled, type, aria attributes and other button props |
| Card | title | string | undefined | Optional card heading |
| Card | children | ReactNode | required | Main card content |
| Card | footer | ReactNode | undefined | Optional footer slot |
| Spinner | label | string | Loading... | Loading text beside animated circle |
| ErrorMessage | message | string | required | Error description |
| ErrorMessage | onRetry | function | undefined | Optional retry button callback |
| SearchInput | value | string | required | Controlled input value |
| SearchInput | onChange | function | required | Receives the new text |
| SearchInput | label | string | undefined | Input label |
| SearchInput | placeholder | string | Search... | Placeholder text |

## Reflection questions

### 1. Why can a normal variable not be used instead of state? What happens when you call the setter?

A normal variable does not tell React that the value changed, so React may not render the component again. Calling a state setter schedules a state update and React renders the component with the new value.

### 2. Why is tasks.push(x); setTasks(tasks); wrong?

`push()` changes the existing array, so the array reference stays the same. React may not detect the change correctly. Use `setTasks((current) => [...current, newTask])` to create a new array.

### 3. What does the dependency array of useEffect control?

The dependency array controls when an effect runs again. Without it, the effect runs after every render. With an empty array, it runs after the initial mount (and cleanup on unmount).

### 4. What is the purpose of ...rest and a slot prop such as footer?

`...rest` passes extra properties such as onClick, disabled and type to the actual button. A slot prop such as footer lets a parent pass JSX into a specific area of a reusable component.

### 5. Why can you not call children.map(...) directly?

`children` can be a single element, text, null or multiple elements, so it is not always an array. React's `Children.toArray()` and `Children.map()` safely work with children. A parent can read a child's props using `child.props`.

### 6. Does fetch throw an error for a 404 response?

No. Fetch normally resolves for HTTP error responses such as 404. Check `response.ok` and throw an error when it is false.

## Screenshots

Place lab screenshots in the `screenshots/` folder. Include the required evidence for Tasks 1–5, including loading, error, pagination, API requests and fallback user card.

## Notes about JSONPlaceholder

JSONPlaceholder simulates POST and DELETE requests. It returns successful responses but does not permanently save the changes. This application therefore stores added posts and deleted IDs in React state during the current session.
