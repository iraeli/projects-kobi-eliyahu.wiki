# Structural Directives (02/08/2019)
Today we have discussed structural directives.
## What do * directive mean?
When angular sees * in the code, it replaces it with an ng-template. 
so this:
```html
<div *ngIf="flag">
  YES!!
</div>
```
is actually translated to this:
```html
<ng-template [ngIf]="flag">
  <div>
    YES!!
  </div>  
</ng-template>
```

## What is the diffrerence between structural directvies and element directives?
Basically, structural directvies are directives that work on templates instead of elements. So instead of receiving `ElementRef` in the constructor, they will receive `TemplateRef` and `ViewContainerRef` to work with. 
- `TemplateRef `is the ng-template that the directive is applied on
- `ViewContainerRef `is an angular helper that allows us to insert elements into the DOM. we use to duplicate the template and plant it inside the correct place in the DOM

## `appIf` directive - our own `ngIf`
We implemented a replcement for `ngIf `where we recieved a single input with the same name of the directive, of type boolean and used it to decide if the create or remove a single copy of the template from the view container

```typescript
  @Input('appIf') set condition(value: boolean) {
    if (value && !this.hasView) {
      // if the value is true, but we do not have an instance of the template
      // create a new instance of the template
      this.viewContainer.createEmbeddedView(this.templateRef);
    } else if (!value && this.hasView) {
      // if the value is false, but we DO have an instance of the template, 
      // clear it
      this.viewContainer.clear();
    }

    this.hasView = value;
  }
```

## Microsyntax
We covered the angular microsyntax which lets us write a lot of directive inputs and local variable declarations in a single short line. The rules are:

| MicroSyntax | Is Translated to... |
| ----------- | ------------------- |
| `let bla` | `let-bla` |
| `let bla2 val` | `let-bla2="val"` |
| `xx val` | `[ngForXx]="val"` |

## appFor
Finaly, we wrote our own for directive, where we did basically the same thing, but with 2 additions:
1. We added an additional input with a different name
2. We created a **context** for the instances of the template.

```typescript
  reset() {
    this.viewContainer.clear();
    if (this._items) {
      let counter = 0;
      for (const item of this._items) {
        let even = (counter % 2 === 0);
        let context = {$implicit: item, counter: counter, even: even};
        this.viewContainer.createEmbeddedView(this.templateRef, context);
        counter++;
      }
    }
  }
```
