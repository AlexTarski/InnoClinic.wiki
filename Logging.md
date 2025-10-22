> [!IMPORTANT]
> For our API projects, we use [compile-time logging source generation](https://learn.microsoft.com/en-us/dotnet/core/extensions/logger-message-generator) combined with [Serilog](https://serilog.net/). This is a modern, convenient, and [fast](https://goatreview.com/high-performance-logging-dotnet/#:~:text=Performance%20Analysis,-Let%27s%20compare%20these&text=The%20source%2Dgenerated%20code%20reveals,the%20benefits%20of%20structured%20logging) logging approach recommended by Microsoft for .NET applications. The auto-generated source code relies on the [`ILogger`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger?view=net-9.0-pp) interface in conjunction with the [`LoggerMessage.Define`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loggermessage.define?view=net-9.0-pp) functionality.

> [!CAUTION]
> Using this logging approach is mandatory for all our .NET projects.

### How to use

First of all, you need to pass the ILogger interface as a parameter to your class constructor:
``` c#
public AccountService(ILogger<AccountService> logger)
{
    _logger = logger ?? throw new DiNullReferenceException(nameof(logger));
}
```

Access to logging methods is provided through the partial `Logger` class. The following example shows how you can use the currently available logging methods:
``` c#
public async Task<IdentityResult> UpdateSelfCreatedUserAsync(Account user)
{
    Logger.DebugStartProcessingMethod(_logger,
         nameof(UpdateSelfCreatedUserAsync));
    user.CreatedBy = user.Id;
    user.UpdatedBy = user.Id;
    Logger.DebugExitingMethod(_logger, nameof(UpdateSelfCreatedUserAsync));
    
    return await _userManager.UpdateAsync(user);
}
```

You can find all currently available logging methods (with descriptions) in the `Logger` class inside the InnoClinic.Shared project.

### Logging hierarchy

Range | Area | Description of Events
-- | -- | --
1000–1099 | Authorization API | Sign-in, sign-out, token issues, access denied, sending error or   information pages, etc.
1100–1299 | Profiles and user management | Profile creation, updates, deletions, role assignments, profile   operations, validation errors etc.
1300–1899 | App core logic | Common category: contains all application workflow logs that are not   covered by the previous categories
1900–1950 | Diagnostics & debugging | Common trace logs, performance metrics, temporary debug messages, not   covered by previous categories
1951–1999 | Common logs | Common critical, error, warning, info logs for all projects


### Specific logging:
If you want to create a new specific logging method, follow these steps:
1. **Review the [table](https://github.com/AlexTarski/InnoClinic/wiki/Logging-hierarchy)** that describes the current hierarchy of logging methods, and define a new `EventId` for your category.

> [!IMPORTANT]
> Your `EventId` should be the next number after the last one used by an existing method in the same category inside the `Logger` class.

> [!TIP]
> For example, if the last used `EventId` number is 1001, your new `EventId` will be 1002.

2. **Discuss with your team lead** (or another responsible person) the necessity of introducing the new logging method before implementation.
