# For ABP developers: where ABP's layers are

AbpWorkflow is an ABP module, but it isn't split into ABP's standard module layers. This page maps one onto the
other, so you can find things where you'd look for them.

| ABP's layer (`abp new -t module`) | In AbpWorkflow |
|---|---|
| `*.Domain.Shared` (constants, enums, error codes) | `AbpWorkflow.Contracts`: what items, extensions and status types are (`IWorkflowItemKind`, `IWorkflowExtension`, `IWorkflowStatusType`), signals and events (`WorkflowTransitionTaken`); `WorkflowErrorCodes` and `WorkflowActivityStates` are in `AbpWorkflow` |
| `*.Domain` (entities, domain services) | `AbpWorkflow`: the entities in `Workflows.cs` (`Workflow`, `WorkflowVersion`, `WorkflowBinding`, `WorkflowActivity`, `ApprovalDecision`) and the runs, the engine (`WorkflowEngine`, `WorkflowRunner`), the catalog of extensions and status types |
| `*.Application.Contracts` (DTOs, service interfaces) | The records the services take and give (`WorkflowDefinition`, `WorkflowItemState`, `WorkflowOpenTransition`…), in `AbpWorkflow`; there are no service interfaces |
| `*.Application` (application services) | `AbpWorkflow`: `WorkflowItems` (bind, start, read, the open transitions, take one, approvals, decide) and `WorkflowService` (normalize, check, create, publish and replace definitions) |
| `*.EntityFrameworkCore` | `AbpWorkflow`: `IWorkflowsDbContext` and `modelBuilder.ConfigureWorkflows()` (`WorkflowsModel.cs`), in schema `workflows`; the host's own context and migrations hold the tables |
| `*.HttpApi` | None: the host puts the services behind its own API, with its own rights |
| `*.HttpApi.Client` | None |
| `*.Web` / `*.Blazor` | None: a host draws its own workflow editor and item panels |
| Background work | `WorkflowWorker`, a hosted service: waits whose time has come, approvals past their timeout, plugins' steps to resume, retried with a growing pause; rows claimed so two servers never take the same one |

## What works the ABP way

- **The module:** `AbpWorkflowModule` with `[DependsOn]`; the engine's services are registered by ABP's conventions.
- **The database:** replace `IWorkflowsDbContext` with your own context (`ReplaceDbContext<IWorkflowsDbContext>()`), call
  `modelBuilder.ConfigureWorkflows()` in its `OnModelCreating`, and add a migration as for your own tables. Your
  context standing in for the engine's is what puts a transition and your item's change in one transaction.
- **Your items join the ABP way:** an `IWorkflowItemKind` of yours, registered with `[ExposeServices]` and
  `ITransientDependency`, tells the engine how to read your items, who may move them and how to save them.
- **Units of work:** every change runs in an ABP unit of work (`WorkflowsDb`), joining the caller's when there is one.
- **Options:** `WorkflowTraceOptions`, read from the `Workflows:Trace` section of configuration.
- **Replacing a part:** each seam (`IWorkflowExtensionSource`, `IWorkflowPeople`, `IWorkflowSiteContexts`,
  `IWorkflowJoinSwitch`, `IWorkflowEvents`) is a service you replace in `ConfigureServices`
  (`context.Services.Replace(ServiceDescriptor.Transient<IWorkflowPeople, MyPeople>())`).
- **Errors:** `UserFriendlyException`, with `WorkflowErrorCodes` where a caller needs to tell one apart (a conflict
  with someone else's change); ABP turns them into its error answers.

## Where it differs, and why

- **Services, not application services:** `WorkflowItems` and `WorkflowService` take the actor (`actorId`) as a
  parameter, so workers, rules and agents call them with the same checks as people; there are no `I*AppService`
  interfaces and no auto API controllers. A host adds the API it wants.
- **Rights are your item kind's, not ABP permissions:** who may take a transition depends on the item (its project, its
  assignee), which ABP's permission definitions can't say; your `IWorkflowItemKind` answers, and can read ABP
  permissions underneath.
- **Definitions are data:** workflows are versioned JSON definitions, published and bound at run time, not code.
- **One main package:** domain, services and EF Core are in `AbpWorkflow`, so a host adds one module; plugins and
  extension libraries reference only `AbpWorkflow.Contracts`, which needs nothing but .NET.
- **Texts:** messages are in English in code; there are no localization resources yet.
- **PostgreSQL:** the model uses `jsonb` for definitions and states.
