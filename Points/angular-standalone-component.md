# Angular Standalone Component

## म्हणजे काय?
**NgModule मध्ये declare न करता** वापरता येणारा component. लागणाऱ्या गोष्टी तो स्वतःच `imports` करतो.

## Versions
- **14:** preview
- **15:** stable
- **19:** default (`standalone: true` लिहायची गरज नाही)

## का आला?
- NgModule चा **boilerplate कमी** करणे
- Dependencies **स्पष्ट** दिसणे
- **Lazy loading** सोपे
- Tree shaking आणि testing सोपे

## Code
```ts
@Component({
  selector: 'app-employee',
  imports: [ReactiveFormsModule, RouterLink],
  templateUrl: './employee.component.html'
})
export class EmployeeComponent {}
```

## Bootstrap (AppModule नको)
```ts
bootstrapApplication(AppComponent, {
  providers: [provideRouter(routes), provideHttpClient()]
});
```

## Lazy Loading
```ts
// route level
{ path: 'emp', loadComponent: () =>
    import('./employee.component').then(m => m.EmployeeComponent) }
```
```html
<!-- template level (Angular 17+) -->
@defer (on viewport) { <app-sales-chart /> }
@placeholder { <p>Loading...</p> }
```

## NgModule vs Standalone
| NgModule | Standalone |
|---|---|
| `declarations` | स्वतःचे `imports` |
| `bootstrapModule` | `bootstrapApplication` |
| Boilerplate जास्त | कमी |

## Interview Answer
> A standalone component doesn't need an NgModule; it imports its own dependencies. It was introduced in Angular 14, became stable in 15 and is the default from 19. It reduces boilerplate, and we can lazy load it on a route with `loadComponent` or inside a template with `@defer`.

## लक्षात ठेवा
**Module नाही → स्वतःचे imports → `loadComponent` / `@defer`**
