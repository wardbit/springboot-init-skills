# Spring Boot Init Skill

> Define development specifications for Spring Boot monolithic projects, supporting multiple technology stack configurations.

## Overview

This skill provides a comprehensive set of standards and best practices for initializing and developing Spring Boot monolithic applications. It covers technology selection, project structure, coding conventions, and provides ready-to-use code templates.

## Features

- **Tech Stack Configuration**: Guidelines for selecting Spring Boot versions (2.x/3.x/4.x), JDK versions, ORM frameworks (MyBatis-Plus, MyBatis-Flex, Jimmer), and authentication solutions (Sa-Token, Spring Security, Shiro).
- **Standardized Project Structure**: Clear definitions for package naming conventions and layer responsibilities (Controller, Service, Mapper, Model).
- **Coding Conventions**: Detailed specifications for writing clean, maintainable code in each layer.
- **Unified Response & Error Handling**: Standardized `BaseResponse` structure and global exception handling mechanisms.
- **Code Templates**: Ready-to-copy code snippets for common components in `references/code-templates.md`.

## Installation

```bash
npx skills add https://github.com/wardbit/springboot-init-skills
```

## Usage

1. **Review Specifications**: Read `SKILL.md` to understand the architectural decisions and coding standards.
2. **Select Tech Stack**: Choose the appropriate combination of Spring Boot, JDK, and libraries based on your project needs.
3. **Use Templates**: Refer to `references/code-templates.md` for boilerplate code (Controllers, Global Exception Handlers, Configs, etc.).

---

# Spring Boot 初始化技能

> 定义 Spring Boot 单体项目的开发规范，支持多种技术栈配置。

## 简介

本技能提供了一套完整的 Spring Boot 单体应用初始化和开发规范。涵盖了技术选型、项目结构、编码规范，并提供了即用型的代码模板。

## 功能特性

- **技术栈配置**：提供 Spring Boot 版本 (2.x/3.x/4.x)、JDK 版本、ORM 框架 (MyBatis-Plus, MyBatis-Flex, Jimmer) 以及认证方案 (Sa-Token, Spring Security, Shiro) 的选型指南。
- **标准化项目结构**：清晰定义包命名规范和各层职责 (Controller, Service, Mapper, Model)。
- **编码规范**：针对每一层提供详细的代码编写规范，确保代码整洁且易于维护。
- **统一响应与异常处理**：标准化的 `BaseResponse` 响应结构和全局异常处理机制。
- **代码模板**：在 `references/code-templates.md` 中提供了常用组件的复制代码片段。

## 安装

```bash
npx skills add https://github.com/wardbit/springboot-init-skills
```

## 使用说明

1. **查阅规范**：阅读 `SKILL.md` 了解架构决策和编码标准。
2. **选择技术栈**：根据项目需求选择合适的 Spring Boot、JDK 和类库组合。
3. **使用模板**：参考 `references/code-templates.md` 获取样板代码（控制器、全局异常处理器、配置类等）。
