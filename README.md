# Boutique Diayma

## Ordre d'exécution avec les breakpoints

1. **Namespace** : `P2FixAnAppDotNetCode`  
   **Classe** : `Startup`  
   **Méthode** : `Startup(IConfiguration)` → constructeur  
   **Mode** : Pas à pas principal (F10) — on ne rentre pas dans le code .NET interne

2. **Namespace** : `P2FixAnAppDotNetCode`  
   **Classe** : `Startup`  
   **Méthode** : `ConfigureServices(IServiceCollection)` ← BREAKPOINT ligne 20  
   **Mode** : Pas à pas principal (F10) — enregistrement des services (ICart, IProductService...)

3. **Namespace** : `P2FixAnAppDotNetCode`  
   **Classe** : `Startup`  
   **Méthode** : `Configure(IApplicationBuilder, IHostingEnvironment)`  
   **Mode** : Pas à pas principal (F10) — configuration du pipeline HTTP

4. **Namespace** : `P2FixAnAppDotNetCode.Controllers`  
   **Classe** : `ProductController`  
   **Méthode** : `Index()` ← BREAKPOINT ligne 15  
   **Mode** : Pas à pas détaillé (F11) — on entre dans `GetAllProducts()` pour voir les données

5. **Namespace** : `P2FixAnAppDotNetCode.Components`  
   **Classe** : `CartSummaryViewComponent`  
   **Méthode** : `Invoke()` ← BREAKPOINT ligne 12  
   **Mode** : Pas à pas sortant (Shift+F11) — le composant est simple, on sort directement
