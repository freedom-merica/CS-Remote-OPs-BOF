# CS-Remote-OPs-BOF to AxScript Conversion

This repository contains converted `.axs` files for use with AdaptixC2, converted from the original Cobalt Strike `.cna` format.

## Files

- **test-hello.axs** - Simple test extension to verify AxScript is working
- **Injection/Injection.axs** - 13 process injection technique BOFs
- **Remote/Remote.axs** - 40+ remote operations BOFs (service control, registry, scheduled tasks, user management, credential extraction, etc.)

## Corrected AxScript Syntax

Based on the official AdaptixC2 Extension-Kit examples, here's the correct syntax:

### 1. Metadata (No `store` property)

```javascript
var metadata = {
    name: "Extension-Name",
    description: "Description of the extension"
};
```

### 2. Command Definition (Use `var`, not `let`)

```javascript
var cmd_example = ax.create_command("cmdname", "Description", "cmdname arg1 arg2");
```

### 3. Adding Arguments

```javascript
// Required positional arguments
cmd_example.addArgString("argname", true, "Description of argument");
cmd_example.addArgInt("number", true, "Description");

// Optional flag arguments
cmd_example.addArgFlagString("-f", "flag", "Description", "default_value");
cmd_example.addArgFlagInt("-n", "num", "Description", 0);
cmd_example.addArgFlagBool("--verbose", "verbose", "Enable verbose output", false);

// Boolean flags (no value)
cmd_example.addArgBool("--enable", "Description");
```

### 4. PreHook Function

```javascript
cmd_example.setPreHook(function (id, cmdline, parsed_json, ...parsed_lines) {
    let arg1 = parsed_json["argname"];
    let arg2 = parsed_json["number"];

    // Pack BOF arguments
    let bof_params = ax.bof_pack("cstr,int", [arg1, arg2]);

    // Build BOF path
    let bof_path = ax.script_dir() + "_bin/example." + ax.arch(id) + ".o";

    // Execute
    ax.execute_alias(id, cmdline, `execute bof ${bof_path} ${bof_params}`, "Task description");
});
```

### 5. Command Group Registration (Required!)

```javascript
var group_name = ax.create_commands_group("Group-Name", [
    cmd_example1,
    cmd_example2,
    cmd_example3
]);

// Register for specific agents and OS
ax.register_commands_group(group_name, ["beacon", "gopher"], ["windows"], []);
//                                     ^agents             ^os        ^empty array
```

## BOF Parameter Types

Common type strings for `ax.bof_pack()`:

- `cstr` - C string (char*)
- `wstr` - Wide string (wchar_t*)
- `int` - 32-bit integer
- `short` - 16-bit integer
- `bin` - Binary data (byte array)

## Directory Structure

Your BOF binaries should be organized as:

```
ExtensionName/
├── extension.axs
└── _bin/
    ├── command1.x64.o
    ├── command1.x86.o
    ├── command2.x64.o
    └── command2.x86.o
```

## Testing

1. Start with **test-hello.axs** to verify your AdaptixC2 AxScript environment works
2. Load via: **Main menu** → **AxScript** → **Script manager** → **Load new**
3. Test commands:
   - `hello`
   - `hello YourName`
   - `echo_test Hello from AxScript!`
   - `test_info`

## Important Notes

### Remote.axs Known Issues

The `Remote.axs` file requires manual updates to match the corrected syntax:

1. **Remove `store: true`** from metadata
2. **Change `let` to `var`** for all command definitions
3. **Update argument syntax** - third parameter is description, use `true` for required
4. **Add command group registration** at the end of the file

Example fix needed:
```javascript
// OLD (incorrect):
let cmd_sc_start = ax.create_command(
    "sc_start",
    "Starts a service",
    "sc_start <SVCNAME> [HOSTNAME]\n" +
    "  SVCNAME  - Service name\n" +
    "  HOSTNAME - Optional. Remote hostname"
);
cmd_sc_start.addArgString("svcname", true);
cmd_sc_start.addArgString("hostname", false);

// NEW (correct):
var cmd_sc_start = ax.create_command("sc_start", "Starts a service", "sc_start MyService");
cmd_sc_start.addArgString("svcname", true, "Service name");
cmd_sc_start.addArgString("hostname", false, "Remote hostname (optional)");
```

## Key Differences from Cobalt Strike .cna

| Cobalt Strike (.cna) | AdaptixC2 (.axs) |
|---------------------|------------------|
| Sleep language | JavaScript |
| `alias commandname { }` | `var cmd = ax.create_command()` |
| `beacon_inline_execute()` | `ax.execute_alias()` |
| `bof_pack($bid, "zz", ...)` | `ax.bof_pack("cstr,cstr", [...])` |
| `script_resource()` | `ax.script_dir()` |
| `barch()` | `ax.arch()` |
| `berror()` | `ax.error()` |
| `blog()` | `ax.log()` |
| Manual command registration | `ax.register_commands_group()` |

## References

- [AdaptixC2 Documentation](https://adaptix-framework.gitbook.io/adaptix-framework/)
- [Extension-Kit GitHub](https://github.com/Adaptix-Framework/Extension-Kit)
- [Original CS-Remote-OPs-BOF](https://github.com/trustedsec/CS-Remote-OPs-BOF)

## License

Maintains original GPL-3.0 license from CS-Remote-OPs-BOF project.
