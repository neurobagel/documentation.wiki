## Cypress Component test snippets

Cypress mounts the component using the vue-test-utils library.
That means, even if the cypress documentation doesn't say so,
you can use anything that the vue-test-utils documentation has
enabled. 

For example, cypress doesn't tell you how to write `listeners` for
events emitted by your component, but you can look up in the 
[vue-test-utils docs](https://v1.test-utils.vuejs.org/api/options.html) how to do it.

Also take a look at:
- the [cypress component test docs](https://docs.cypress.io/guides/component-testing/quickstart-vue) (somewhat incomplete)
- [vue-test-utils mount docs](https://v1.test-utils.vuejs.org/api/#mount) (remember that cypress has a slightly different syntax for assertions, using the `cy.xyz()` commands)
- the [Vue testing handbook](https://lmiller1990.github.io/vue-testing-handbook/vuex-in-components.html) (has some nice patterns, but not for cypress)

Also note that we are using Vue2 (specifically Nuxt2) and that many docs now start assuming that you use Vue3 (and thus different store libraries, component APIs, test library version, etc). So sometimes examples may be written for Vue3 and not work for us on Vue2.

### Pass info into the component
When a component relies on information being passed to it by other parts of the app,
then we need to 
1. simulate ("mock") this information when the component is tested
in isolation during a component test. 
2. pass the simulated information to the component in a way that 
looks as if it came from the expected source

Components in Vue can receive information in a number of different ways:
- as props
- via provide / inject
- from a global store
- ...

Below are examples for how you can mock each of these and pass them to the 
component during a component test.

#### pass a prop
```javascript
cy.mount(myComponent, {  
    propsData: {
      "myProp": "hasSomeValue"
      }
    }
);
```

#### pass a vuex Getter
```javascript
cy.mount(myComponent, {  
    computed: {
      myGetter: () => {
          return "myGetterValue"
        }
    }
);
```

#### pass a vuex Getter that takes an argument
```javascript
cy.mount(myComponent, {  
    computed: {
      myGetter: () => (myGetterArgument) {
          return "myReturnedValue" + myGetterArgument
        }
    }
);
```

#### pass a vuex state object
```javascript
cy.mount(myComponent, {  
    mocks: {
      $store: {
        state: { myStateObject: "myStateValue" }
      }
    }
);
```

### Respond to information coming out of the component

Components may have to send information to other parts of the app when certain events occur
or conditions are met. When the component is tested in isolation during a component test,
these other parts of the app don't exist. However, during a component test we only care about the component.
So the only thing we need to test is that the component emits the right type of information
in the right situations. We don't have to simuate other parts and how they would respond to 
this information (this is done during full integration tests instead). 

As with passing data to components, there are different ways data can come out of components:

- emitted events
- store mutations and actions

Below are some snippets for how you can listen to these types of data flows in a component test.


#### listen to a vuex state mutation being committed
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


#### Listen to a vuex state action being dispatched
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


#### Check that a specific payload was sent with the mutation / action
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