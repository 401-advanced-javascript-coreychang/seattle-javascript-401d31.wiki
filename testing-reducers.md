# Reducers
-the reducer is a pure function that takes the previous state and an action, and returns the next state.

## Pure functions
-It’s a function that produces no side effects; given the same input, will always return the same output; doesn’t rely on external state. (easy to test)

## boilerplate example:
`describe('team reducer', () => {`
  `it('should return the initial state');`
  `it('should handle GET_POST_SUCCESS');`
  `it('should handle UPDATE_POST_SUCCESS');`
  `it('should handle GET_POST_FAIL');`
  `it('should handle GET_POST_START');`
`});`

## test and mock data
`describe('post reducer', () => {`
  `it('should return the initial state', () => {`
    `expect(reducer(undefined, {})).toEqual({});`
  `});`

  `it('should handle GET_POST_START', () => {`
    `const startAction = {`
      `type: actions.GET_POST_START`
    `};`
    `// it's empty on purpose because it's just starting to fetch posts`
    `expect(reducer({}, startAction)).toEqual({});`
  `});`

  `it('should handle GET_POST_SUCCESS', () => {`
    `const successAction = {`
      `type: actions.GET_POST_SUCCESS,`
      `post: getPostMock.data, // important to pass correct payload, that's what the tests are for ;)`
    `};`
    `expect(reducer({}, successAction)).toEqual(getPostMock.data);`
  `});`

  `it('should handle UPDATE_POST_SUCCESS', () => {`
    `const updateAction = {`
      `type: UPDATE_POST_SUCCESS,`
      `post: getPostMock.data,`
    `};`
    `expect(reducer({}, updateAction)).toEqual(getPostMock.data);`
  `});`

  `it('should handle GET_POST_FAIL', () => {`
    `const failAction = {`
      `type: actions.GET_POST_FAIL,`
      `error: { success: false },`
    `};`
    `expect(reducer({}, failAction)).toEqual({ error: { success: false } });`
  `});`
`})`;
