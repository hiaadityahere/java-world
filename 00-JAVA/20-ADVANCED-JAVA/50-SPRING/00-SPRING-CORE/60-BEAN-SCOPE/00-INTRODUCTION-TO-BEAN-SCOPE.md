# Scope of a Bean
Scope of a bean means the lifecycle and visibility of a bean managed by the Spring IoC Container.

To define the scope of a bean, we have `@Scope` annotation.

## @Scope
**@Scope** is a class-level or method-level annotation which is used to tell the Spring IoC Container what scope or lifecycle an object should have, such as Singleton, Prototype, Request, or Session.

By default @Scope of a bean is singleton.

> Read here for [Singleton Design Pattern](../../../../10-CORE-JAVA/25-SINGLETON-DESIGN-PATTERN/00-SINGLETON-INTRODUCTION.md).

## Types of Bean Scope
1. Singleton
2. Prototype
3. Session
4. Application
5. WebSocket