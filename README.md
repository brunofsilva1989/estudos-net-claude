# Carreira em T — Estudo Aprofundado .NET

Guia de estudos interativo para dominar o ecossistema .NET com profundidade progressiva. A estrutura em "T" combina um tronco vertical de C# em três níveis com trilhos horizontais de Infraestrutura e Boas Práticas.

## Acesso

Abra o arquivo `index.html` diretamente no navegador — sem servidor, sem instalação.

## Estrutura dos tópicos

Cada tópico contém cinco seções:

- **Teoria** — explicação técnica com o que realmente importa saber
- **Código** — exemplo real e comentado
- **Armadilha** — o erro que derruba a maioria dos devs naquele tema
- **Exercício** — prática dirigida para fixar o conteúdo
- **Quando usar** — contexto prático de aplicação no trabalho

## Trilhos de estudo

### C# — Nível 1 (Fundamentos)

| Tópico | Descrição |
|--------|-----------|
| Lógica de Programação | Sequência, decisão e repetição; modelagem de problemas |
| C# - Fundamentos | Tipos de valor vs referência, nullable, pattern matching |
| Orientação a Objetos | Encapsulamento, herança, polimorfismo, abstração |
| Coleções | `List<T>`, `Dictionary`, `HashSet`, `Queue`, `Stack` e complexidade |
| System.IO | Streams, FileStream, StreamReader/Writer, caminhos cross-platform |
| Gerenciamento de Memória | GC, gerações, `IDisposable`, `using`, vazamentos |
| NuGet | SemVer, dependências transitivas, auditorias de segurança |

### C# — Nível 2 (Intermediário)

| Tópico | Descrição |
|--------|-----------|
| CLR | JIT, IL, AOT, assemblies, metadata, tiered compilation |
| Injeção de Dependências | IoC, `IServiceCollection`, lifetimes Transient/Scoped/Singleton |
| LINQ | Deferred execution, `IEnumerable` vs `IQueryable`, operadores |
| Serialização | `System.Text.Json`, atributos, conversores customizados |
| Multithreading | `async/await`, `Task`, `Parallel`, race conditions, `lock` |
| ASP.NET Core | Pipeline de middleware, Minimal APIs, model binding, DI integrada |
| Dapper | Micro-ORM, queries parametrizadas, multi-mapping, CQRS |

### C# — Nível 3 (Avançado)

| Tópico | Descrição |
|--------|-----------|
| Delegates e Eventos | `Func`, `Action`, multicast, padrão Observer, vazamentos de memória |
| Lambdas e Closures | Captura de variáveis, `Expression<Func<T>>`, árvores de sintaxe |
| Contêineres | Docker, multi-stage build, Docker Compose, Kubernetes |
| Microsserviços | Saga, API Gateway, Polly, circuit breaker, mensageria |
| Reflection e Atributos | Metaprogramação, atributos customizados, source generators |
| MAUI | MVVM, data binding, `INotifyPropertyChanged`, MVVM Toolkit |

### Infraestrutura

| Tópico | Descrição |
|--------|-----------|
| Git e GitHub | Branches, merge vs rebase, `reflog`, fluxo de trabalho em time |
| HTTP | Verbos, status codes, idempotência, CORS, `HttpClient` |
| JSON | Estrutura, JSON Schema, convenções de nomenclatura, ISO 8601 |
| Linha de Comando | Pipes, redirecionamento, variáveis de ambiente, .NET CLI |
| Cloud | IaaS/PaaS/Serverless, Azure, escalabilidade, custos |
| SQL | JOINs, índices, transações ACID, planos de execução |

### Boas Práticas

| Tópico | Descrição |
|--------|-----------|
| SOLID | SRP, OCP, LSP, ISP, DIP com exemplos antes/depois |
| Clean Architecture | Camadas concêntricas, regra de dependência, Ports & Adapters |
| Clean Code | Nomes reveladores, funções pequenas, DRY, princípio da menor surpresa |

## Funcionalidades da interface

- **Mapa em T** — visão geral de todos os tópicos organizados por trilho e nível
- **Barra lateral** — navegação rápida com progresso por trilho
- **Progresso geral** — barra de conclusão baseada em tópicos marcados como feitos
- **Busca** — pesquisa em tempo real por título, teoria e código (`Ctrl+K`)
- **Navegação entre tópicos** — avançar e voltar sem sair do painel
- **Marcar como concluído** — estado salvo no `localStorage` do navegador
- **Responsivo** — funciona em dispositivos móveis com sidebar recolhível

## Tecnologias

- HTML + CSS + JavaScript puro — sem dependências externas
- Persistência via `localStorage` do navegador
- Syntax highlighting manual por tokens CSS
