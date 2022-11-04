## Cypress Component test snippets
### pass a prop
```javascript
cy.mount(myComponent, {  
    propsData: {
      "myProp": "hasSomeValue"
      }
    }
);
```

### pass a vuex Getter
```javascript
cy.mount(myComponent, {  
    computed: {
      myGetter: () => {
          return "myGetterValue"
        }
    }
);
```

### pass a vuex Getter that takes an argument
```javascript
cy.mount(myComponent, {  
    computed: {
      myGetter: () => (myGetterArgument) {
          return "myReturnedValue" + myGetterArgument
        }
    }
);
```

### pass a vuex state object
```javascript
cy.mount(myComponent, {  
    mocks: {
      $store: {
        state: { myStateObject: "myStateValue" }
      }
    }
);
```

### listen to a vuex state mutation being committed
```javascript
const mockStore = {  
    commit: () => {  
    }  
};  
cy.spy(mockStore, 'commit').as('commitSpy');

cy.mount(myComponent, {  
    mocks: {  
      $store: mockStore  
    }
);

cy.get("something").click(); // or do something to evoke the mutation
cy.get("@commitSpy").should('have.been.calledOnce');
```
You can chain assertions off of `should`, see [the docs](https://docs.cypress.io/guides/references/assertions#Sinon-Chai).


### Listen to a vuex state action being dispatched
```javascript
const mockStore = {  
    dispatch: () => {  
    }  
};  
cy.spy(mockStore, 'dispatch').as('dispatchSpy');

cy.mount(myComponent, {  
    mocks: {  
      $store: mockStore  
    }
);

cy.get("something").click(); // or do something to evoke the mutation
cy.get("@commitSpy").should('have.been.calledOnce');
```


### Check that a specific payload was sent with the mutation / action
```javascript
const mockStore = {  
    commit: () => {  
    }  
};  
cy.spy(mockStore, 'commit').as('commitSpy');

cy.mount(myComponent, {  
    mocks: {  
      $store: mockStore  
    }
);

cy.get("something").click(); // or do something to evoke the mutation
cy.get("@commitSpy").should("have.been.calledWith", "myMutationName", {value: "My arbitrary payload object"});
```