```
State {
  form: {
    config: {
      name: 'form',
      title: 'Default title',
      method: 'get',

    },
    style: {},
    components: [
      {
        title: 'Component title',
        id: 1,
        formControl: {
          type: 'select',
          config: {
            name: 'form-select',
            defaultValue: 'option1',
            placeholder: '',
            size: 'm',
            options: [
              {value: 'option1', label: 'Option 1'},
              {value: 'option2', label: 'Option 2'}
            ]
          },
          style: {}
        }
      }
    ]
  },
  currentComponentId: 2,
  currentControl: {
    type: 'input',
      config: {
      name: '',
        defaultValue: 'value',
        placeholder: 'Input value',
        size: 'm',
        options: undefined
    },
    style: {}
  }
}
```