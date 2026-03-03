# 15 — Proyecto Final: API REST en TypeScript

## Objetivo

Construir una API REST completa y profesional en TypeScript integrando todo lo aprendido en el curso: arquitectura Repository/Service/Controller, Zod, errores tipados y tests.

## Requisitos

### Funcionalidad
- CRUD completo de artículos con persistencia en memoria (o BD si quieres)
- Autenticación simulada con JWT (sin BD, usuarios hardcodeados para simplificar)
- Sistema de roles: `admin`, `editor`, `author`
- Validación con Zod en todos los endpoints
- Paginación y búsqueda en `GET /articles`

### Endpoints

| Método | Ruta | Auth | Descripción |
|--------|------|------|-------------|
| POST | `/auth/login` | No | Devuelve JWT |
| GET | `/articles` | No | Lista paginada |
| GET | `/articles/:id` | No | Uno por id |
| POST | `/articles` | Sí | Crea artículo |
| PATCH | `/articles/:id` | Sí (autor o admin) | Actualiza |
| DELETE | `/articles/:id` | Sí (admin) | Elimina |
| POST | `/articles/:id/publish` | Sí (editor o admin) | Publica |

### Requisitos técnicos
- [ ] Arquitectura Repository → Service → Controller
- [ ] Tipos exportados desde un módulo `src/types/` o `@blog/shared`
- [ ] Validación con Zod en todos los inputs
- [ ] `HttpError` / `AppError` para errores tipados
- [ ] Error handler centralizado
- [ ] `asyncHandler` wrapper para routes async
- [ ] Tests de integración cubriendo happy path y casos de error
- [ ] Sin ningún `any` en el código
- [ ] `npm run typecheck` pasa sin errores

## Estructura sugerida

```
15-ts-api-final/
├── src/
│   ├── config/
│   │   └── index.ts
│   ├── errors/
│   │   └── AppError.ts
│   ├── interfaces/
│   │   └── IArticleRepository.ts
│   ├── repositories/
│   │   └── InMemoryArticleRepository.ts
│   ├── services/
│   │   └── ArticleService.ts
│   ├── controllers/
│   │   └── ArticleController.ts
│   ├── middlewares/
│   │   ├── auth.ts
│   │   ├── validate.ts
│   │   └── errorHandler.ts
│   ├── routes/
│   │   ├── auth.ts
│   │   └── articles.ts
│   ├── schemas/
│   │   └── article.ts
│   ├── utils/
│   │   └── asyncHandler.ts
│   └── app.ts
├── tests/
│   ├── auth.test.ts
│   ├── articles.test.ts
│   └── permissions.test.ts
├── tsconfig.json
└── package.json
```

## Criterios de evaluación

- [ ] Todos los endpoints funcionan
- [ ] Sin ningún `any` (`npm run typecheck` pasa limpio)
- [ ] Los errores son instancias de `AppError` con el status correcto
- [ ] Los tests cubren: autenticación, CRUD, permisos y validación
- [ ] El código sigue la arquitectura del ejercicio 06
