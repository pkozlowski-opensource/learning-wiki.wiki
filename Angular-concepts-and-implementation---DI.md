# Services

Considering a simple "service" class annotated with `@Injectable`:

```typescript
@Injectable()
export class DeepService {}
```

## Generated code

For the example in question we are going to get the following generated code:

```javascript
class DeepService {}
DeepService.ɵfac = function DeepService_Factory(t) {
  return new (t || DeepService)();
};
DeepService.ɵprov = ɵɵdefineInjectable({
  token: DeepService,
  factory: DeepService.ɵfac,
});
```

We should notice that our example service got 2 static methods generated:

- a provider definition used to configure an injector; 
- a factory function - it is used by an `Injector` to actually create instances of a given service;

## Runtime processing

The `defineInjectable()` call just creates runtime data structures from the generated code. It has, essentially, the same fields as generated code and one notable addition: the `value` field. The `value` field holds the created provider instance.


# Module importing another module

Let's extend the example further by looking at a module that imports another module with providers:

```typescript
@NgModule({
  imports: [DeepNgModule],
  providers: [StuffService],
})
export class StuffModule {}
```

we will get:

```javascript
class StuffModule {}
StuffModule.ɵfac = function StuffModule_Factory(t) {
  return new (t || StuffModule)();
};
StuffModule.ɵmod = ɵɵdefineNgModule({
  type: StuffModule,
});
StuffModule.ɵinj = ɵɵdefineInjector({
  providers: [StuffService],
  imports: [[DeepNgModule]],
});
```

This example _again_ shows that the `Injector` configuration is _completely_ separated from the other metadata. The `ɵɵdefineInjector` call once again converts generated code into runtime metadata with 2 fields: `providers` and `imports`;

# Booting up an Injector

Given the generated code someone, at some point, needs to create an `Injector` starting with a given module. Most of the creation logic sits in the `R3Injector` class constructor and the private `processInjectorType` helper method. I don't fully understand the logic (it is some form of tree traversal) but it is clear to me that:
* the actual list of providers is built at runtime;
