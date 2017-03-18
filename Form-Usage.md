## Basic example

Generally, you can use form's `$` method when rendering your inputs. This method generates a set of properties that are consumed by input components.

```javascript
class UserForm extends Form {
  render() {
    return (
      <div>
        <TextField {...this.$('firstName')} />
        <TextField {...this.$('lastName')} />

        <button onClick={this.save.bind(this)}>Save</button>
      </div>
    );
  }
}
```

## Nested Fields

Form's `$` method accepts a string as an argument. This string represents _input name_ - a dot-separated value that specifies input's nesting and/or position in collection. For example, `'address.city'`, `'favoriteLanguages.1'`, `'items.0.amount'` are all valid input names. Form example bellow deals with address object nested under `address` property of it's `attrs`.

```javascript
class RegistrationForm extends Form {
  render() {
    return (
      <div>
        <TextField {...this.$('email')} />

        <Select {...this.$('address.country')} options={countries} />
        <TextField {...this.$('address.city')} />
        <TextField {...this.$('address.streetLine')} />

        <button onClick={this.save.bind(this)}>Save</button>
      </div>
    );
  }
}
```

## Custom `onChange` handler

Custom `onChange` handler is passed in additional parenthesis after `$` function call. It's first argument is handler itself, and subsequent values are bound to handler function call. 

```javascript
class OrderForm extends Form {
  changeItem(value) {
    this.set({
      item: value,
      amount: null
    });
  }

  render() {
    return (
      <div>
        <Select {...this.$('item')(this.changeItem)} options={['Item 1', 'Item 2']} />
        <Select {...this.$('amount')} options={['10', '50', '100']} />

        <button onClick={this.save.bind(this)}>Save</button>
      </div>
    );
  }
}
```