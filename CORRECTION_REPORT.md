# Webserv Correction Report

Full analysis of the project against the evaluation criteria (`correctif.txt`).
Issues are categorized by severity:
- **GRADE 0** = Instant fail, evaluation stops
- **CRITICAL** = Major point loss, likely fails the section
- **IMPORTANT** = Loses points in the section
- **MINOR** = Small deductions or polish

---

## Section 1: Check the Code and Ask Questions

### 1.1 I/O Multiplexing Function
**Status: PASS**
The project uses `poll()` which is a valid equivalent of `select()`.
- File: `Server.hpp:10` includes `<poll.h>`
- File: `Server.cpp:129` calls `poll()` in the main loop

### 1.2 Single poll() in the Main Loop
**Status: PASS**
There is one `poll()` call at `Server.cpp:129` inside the `while (_running)` loop.

### 1.3 poll() Checks Read and Write AT THE SAME TIME
**Status: PASS**
The `_fds` vector contains both listen sockets (POLLIN) and client sockets (POLLIN and/or POLLOUT). A single `poll()` call monitors all of them simultaneously.

### 1.4 One Read or One Write Per Client Per poll()
**Status: GRADE 0 RISK**
**File:** `Server.cpp:163-191`

The current code handles BOTH read and write for the same client in the same poll iteration:
```cpp
if (!isListenSocket && (revents & POLLIN))
{
    handleClientRead(i);
    // NO continue here! Falls through to POLLOUT check
}

if (!isListenSocket && (_fds[i].revents & POLLOUT))
{
    // ... send
}
```

**Problem:** After handling the read, the code falls through and may also handle a write in the same iteration. The evaluation explicitly requires **only one read OR one write per client per poll()**.

**Additional bug:** After `handleClientRead`, `_fds[i]` may reference a different fd if the client was removed (after fixing issue 1.5). This is also a logic error.

**Fix:** Add `continue;` after `handleClientRead(i)` to ensure only one operation per client per poll iteration.

---

### 1.5 Error on read/recv/write/send Removes Client
**Status: GRADE 0 RISK**
**File:** `Server.cpp:208-215`

```cpp
void Server::handleClientRead(size_t i)
{
    int fd = _fds[i].fd;
    char buffer[BUFFER_SIZE];

    int bytes = recv(fd, buffer, sizeof(buffer), 0);
    if (bytes <= 0)
        return;  // BUG: client is NOT removed!
```

**Problem:** When `recv()` returns:
- `0` = client disconnected gracefully
- `-1` = error occurred

In both cases, the client is **NOT removed** from `_fds` or `_clients`. This means:
- The fd stays in the poll set forever
- poll() keeps reporting events on a dead/errored socket
- Connections accumulate (fd leak, memory leak)
- Server eventually runs out of file descriptors

**Fix:** Close the fd, erase from `_clients`, and erase from `_fds` when `recv()` returns `<= 0`.

---

### 1.6 Return Value of read/recv/write/send Correctly Checked
**Status: GRADE 0 RISK**

**recv() - `Server.cpp:213`:**
```cpp
int bytes = recv(fd, buffer, sizeof(buffer), 0);
if (bytes <= 0)
    return;
```
- Uses `int` instead of `ssize_t` (recv returns `ssize_t`)
- Checks `<= 0` which covers both -1 and 0, but does nothing useful (no cleanup)
- The evaluation says: "checking only -1 or 0 values is not enough, both should be checked" - meaning each case should be handled appropriately

**send() - `Server.cpp:174`:**
```cpp
ssize_t sent = send(fd, responseStr.c_str(), responseStr.size(), 0);
if (sent < 0)
{
    ...
}
// What if sent == 0? Not checked!
// What if sent < responseStr.size()? Partial send not handled!
```
- `sent == 0` is not checked
- Partial sends are not handled (remaining data is lost)

**Fix:**
- Use `ssize_t` for recv return value
- Handle `recv() == 0` (disconnect) and `recv() == -1` (error) separately, removing client in both cases
- Handle `send() == 0` and partial sends (`sent < total`)

---

### 1.7 errno Check After read/recv/write/send
**Status: GRADE 0**
**File:** `Server.cpp:173-184`

```cpp
errno = 0;  // Reset errno before the system call
ssize_t sent = send(fd, responseStr.c_str(), responseStr.size(), 0);
if (sent < 0)
{
    if (errno != EAGAIN && errno != EWOULDBLOCK)  // CHECKS ERRNO!
    {
        close(fd);
        _clients.erase(fd);
        _fds.erase(_fds.begin() + i);
    }
    continue;
}
```

**The evaluation explicitly states: "If errno is checked after read/recv/write/send, the grade is 0 and the evaluation process ends now."**

The code explicitly resets errno before the call and checks it after. This is an **automatic grade 0**.

**Fix:** Remove all errno checks after send/recv. Since POLLOUT indicates the socket is writable, if `send()` returns -1, treat it as a real error and remove the client. Do not check errno at all.

---

### 1.8 All I/O Through poll()
**Status: RISK**
**File:** `CGI.cpp:157-176`

The CGI implementation does blocking reads and writes on pipe file descriptors **without going through poll()**:

```cpp
// Writing to CGI stdin pipe (line 162)
ssize_t n = write(inPipe[1], req.body.c_str() + written, req.body.size() - written);

// Reading from CGI stdout pipe (line 175)
while ((bytes = read(outPipe[0], buffer, sizeof(buffer))) > 0)
```

The evaluation says: *"Writing or reading ANY file descriptor without going through the select() (or equivalent) is strictly FORBIDDEN."*

**Fix:** Use `poll()` on the pipe fds before reading/writing them. Set pipes to non-blocking and poll with a timeout.

---

### 1.9 Compilation
**Status: PASS** (needs verification)
The Makefile uses `c++ -std=c++98 -Wall -Wextra -Werror` and has proper dependency rules. Run `make re` to verify no re-link issues.

---

## Section 2: Configuration

### 2.1 HTTP Status Codes
**Status: PARTIAL**
**File:** `Response.cpp:6-21`

The `getReasonPhrase()` function only handles these status codes:
```
200 OK, 201 Created, 301 Moved Permanently, 400 Bad Request,
403 Forbidden, 404 Not Found, 405 Method Not Allowed,
413 Content Too Large, 500 Internal Server Error
```

**Missing common codes:**
- `302 Found` (needed for redirects)
- `204 No Content`
- `408 Request Timeout`

**Fix:** Add the missing status codes, especially 302 for redirects.

---

### 2.2 Multiple Servers with Different Ports
**Status: PASS**
The `init()` function creates a listening socket per server config. Multiple servers on different ports work correctly. Config files like `multi_port.conf` demonstrate this.

---

### 2.3 Multiple Servers with Different Hostnames
**Status: PARTIAL**
**File:** `Server.cpp` (entire init + routing)

The server stores `server_names` in the config but **never uses them for routing**. When a request comes in, the server routes purely based on which listening socket accepted the connection, not the `Host` header.

For the basic test (different ports, different hostnames), this works because different ports map to different configs. But true virtual hosting (same port, different hostnames) is **not supported**.

The `--resolve` test from the evaluation (`curl --resolve example.com:80:127.0.0.1 http://example.com/`) would work as long as each hostname is on a different port.

**Fix (minimal):** Ensure the multi_port.conf has servers with different hostnames on different ports. This satisfies the basic test.
**Fix (complete):** Implement Host header matching to select the correct ServerConfig when multiple configs share a port.

---

### 2.4 Default Error Pages
**Status: CRITICAL - NOT IMPLEMENTED**
**File:** `Config.cpp:253-296`

The `error_page` directive is listed as valid in `is_valid_server_directive()`, but it is **never parsed or stored**. The parsing code in `fill_server()` has no handler for `error_page`:

```cpp
// After client_max_body_size handling, there's just a comment:
// autres directives optionnelles : error_page, client_max_body_size
```

And even though `ServerConfig` has `std::map<int, std::string> error_pages`, it's never populated. The response builder never checks for custom error pages either.

**Fix:**
1. Add `error_page` parsing in `fill_server()`:
   ```cpp
   else if (key == "error_page") {
       std::istringstream epIss(value);
       int code;
       std::string path;
       if (epIss >> code >> path) {
           serv.error_pages[code] = path;
       }
   }
   ```
2. In `buildResponse()`, after building the response, check if a custom error page exists:
   ```cpp
   if (res.statusCode >= 400 && config.error_pages.count(res.statusCode)) {
       std::string errorPagePath = config.root + config.error_pages[res.statusCode];
       std::ifstream f(errorPagePath.c_str());
       if (f.is_open()) {
           std::stringstream buf;
           buf << f.rdbuf();
           res.body = buf.str();
       }
   }
   ```
3. Create actual error page files (e.g., `www/404.html`).

---

### 2.5 Client Body Size Limit
**Status: PASS**
**File:** `Response.cpp:63-70`

```cpp
if (config.client_max_body_size > 0 && req.body.size() > config.client_max_body_size)
{
    Response res;
    res.statusCode = 413;
    res.body = "Payload Too Large";
    ...
}
```

Works correctly. Returns 413 when body exceeds limit.

---

### 2.6 Routes to Different Directories
**Status: PASS**
**File:** `CGI.cpp:408-444` (`matchLocation`)

Location matching uses longest-prefix match, which correctly routes different URI paths to different locations with different root directories.

---

### 2.7 Default Index File for Directory
**Status: PASS**
**File:** `CGI.cpp:258-262`

```cpp
if (uri == "/" && !index.empty()) {
    uri = "/" + index;
}
```

When requesting a directory, the configured index file is served.

---

### 2.8 Allowed Methods Per Route
**Status: PASS**
**File:** `Utils.cpp:15-26` and `Response.cpp:54-61`

The `isMethodAllowed()` function checks if the request method is in the location's allowed methods list. Returns 405 if not allowed.

---

## Section 3: Basic Checks

### 3.1 GET, POST, DELETE
**Status: PASS**
All three methods are implemented:
- GET: `CGI.cpp:249-339` (`handleGet`)
- POST: `CGI.cpp:341-385` (`handlePost`)
- DELETE: `CGI.cpp:387-406` (`handleDelete`)

### 3.2 Unknown Requests Don't Crash
**Status: PASS**
**File:** `Response.cpp:89-93`

Unknown methods return 405:
```cpp
else
{
    res.statusCode = 405;
    res.body = "Method Not Allowed";
}
```

### 3.3 Correct Status Codes
**Status: MOSTLY PASS**
Status codes are generally appropriate:
- 200 for successful GET/POST
- 201 for successful upload
- 301 for directory redirect
- 400, 403, 404, 405, 413, 500 used correctly

### 3.4 Upload and Retrieve Files
**Status: PASS**
POST with `upload_path` saves files (`CGI.cpp:354-379`). GET can retrieve them from the uploads directory.

---

## Section 4: CGI

### 4.1 CGI Works
**Status: PASS (with caveats)**
CGI execution via `executeCgi()` works for basic scripts. GET and POST are supported.

### 4.2 CGI Runs in Correct Directory
**Status: CRITICAL - NOT IMPLEMENTED**
**File:** `CGI.cpp:103-152`

The child process does NOT `chdir()` to the script's directory before `execve()`. This means relative path file access in CGI scripts will be relative to wherever the server was started, not the script's directory.

**Fix:** Add `chdir()` before `execve()` in the child process:
```cpp
if (pid == 0)
{
    // chdir to script directory
    std::string dir = scriptPath.substr(0, scriptPath.rfind('/'));
    if (!dir.empty())
        chdir(dir.c_str());
    
    // ... rest of child code
}
```

### 4.3 CGI Error Handling
**Status: PASS**
- Script not found: 404
- Script not readable: 403
- Script not executable: 403/500
- exec failure: 500
- Invalid CGI output: 500

### 4.4 CGI Environment Variables
**Status: IMPORTANT - INCOMPLETE**
**File:** `CGI.cpp:114-132`

Only 5 env vars are set:
- `REQUEST_METHOD`
- `QUERY_STRING`
- `SERVER_PROTOCOL`
- `CONTENT_LENGTH`
- `CONTENT_TYPE`

**Missing standard CGI variables:**
- `PATH` - **Critical!** Without this, `#!/usr/bin/env python3` shebangs fail because `env` cannot find `python3`
- `SCRIPT_FILENAME`
- `SCRIPT_NAME`
- `PATH_INFO`
- `SERVER_NAME`
- `SERVER_PORT`

**Fix:** Add at minimum `PATH` from the parent's environment, and `SCRIPT_FILENAME`.

### 4.5 CGI Infinite Loop / Timeout
**Status: IMPORTANT - NO TIMEOUT**
**File:** `CGI.cpp:175-181`

```cpp
while ((bytes = read(outPipe[0], buffer, sizeof(buffer))) > 0)
    output.append(buffer, bytes);
// ...
waitpid(pid, &status, 0);  // Blocks forever if CGI hangs!
```

If a CGI script has an infinite loop, the server blocks forever. There is no timeout mechanism.

**Fix:** Add a timeout:
- Use `alarm()` or track elapsed time
- Use `poll()` with a timeout on the pipe fd before reading
- Kill the child process if timeout exceeded

---

## Section 5: Browser Checks

### 5.1 Serve Static Website
**Status: PASS**
The server can serve HTML, CSS, and JS files from the configured root directory.

### 5.2 Wrong URL Returns 404
**Status: PASS**
Non-existent files return 404.

### 5.3 Directory Listing
**Status: PASS**
**File:** `Utils.cpp:73-98` and `CGI.cpp:305-310`

When `autoindex on` is configured and no index file exists, a directory listing is generated.

### 5.4 Redirected URL
**Status: CRITICAL - NOT IMPLEMENTED**
**File:** `Config.hpp:21` and `Config.cpp`

The `Location` class has a `redirect` field, but:
1. The `return` directive is NOT in `is_valid_location_directive()` - it would be rejected as an unknown directive
2. The `redirect` field is never populated
3. The response builder never checks for redirects

The config `default.conf:45-46` has:
```
location /redirect {
    return /;
}
```
This would be rejected by the parser as an unknown directive.

**Fix:**
1. Add `"return"` to `is_valid_location_directive()`
2. Parse `return` in `fill_location()` and store in `loc.redirect`
3. In `buildResponse()`, check for redirect before method handling:
   ```cpp
   if (!loc->redirect.empty()) {
       Response res;
       res.statusCode = 301;
       res.headers["Location"] = loc->redirect;
       res.body = "";
       finalizeResponseHeaders(res);
       return res;
   }
   ```

---

## Section 6: Port Issues

### 6.1 Multiple Ports, Different Websites
**Status: PASS**
Config `multi_port.conf` has servers on ports 9090 and 9091 with different settings. This works.

### 6.2 Same Port Multiple Times Should Fail
**Status: PARTIAL**

Currently, if two server blocks have the same port, the second `bind()` fails and the entire server exits (returns 1 in `init()`). This technically "doesn't work" as required, but:
- The error message is just `perror("bind")` - not very descriptive
- It kills the entire server instead of just rejecting the duplicate

**Fix (better):** Detect duplicate ports during config parsing or init, and either:
- Reject the config with a clear error message, OR
- Skip the duplicate and log a warning

### 6.3 Multiple Instances with Common Ports
**Status: PASS**
If a second instance tries to bind the same port, `bind()` fails and the second instance exits. This is correct OS-level behavior.

---

## Section 7: Siege & Stress Test

### 7.1 Availability Above 99.5%
**Status: HIGH RISK**

Several issues could cause failures under stress:
1. **recv() error doesn't remove client** (Issue 1.5) - dead connections accumulate
2. **No timeout for slow/dead connections** - connections hang forever
3. **Connection immediately closed after response** (`Server.cpp:187-189`) - no keep-alive, every request opens a new TCP connection. This increases overhead significantly.
4. **Blocking CGI** - if any CGI request comes in, all clients are blocked

### 7.2 No Memory Leaks
**Status: RISK**
**File:** `Server.cpp:14-16`

```cpp
void Server::shutdown(){
    exit(0);
}
```

The `shutdown()` function calls `exit(0)` directly:
- No sockets are closed
- No client memory is freed
- Destructors may not run

The OS reclaims everything on `exit()`, so `leaks` tool might show this as clean. But `valgrind` would show issues if the server is stopped cleanly.

**Fix:** Properly close all sockets and clear all data structures before exiting.

### 7.3 No Hanging Connections
**Status: RISK**
No client timeout is implemented. A client that connects but never sends data (or sends data very slowly) will stay in the poll set forever.

**Fix:** Track connection time per client, and disconnect clients that have been idle too long.

---

## Section 8: Config File Issues

### 8.1 `default.conf` - Contains Parse Errors
**File:** `config/default.conf:13,15`
```
ok man          ← random text, no semicolon
coucoucacao;    ← unknown directive
```
These cause the server block to be rejected by the parser. A default config should be valid.

**Fix:** Remove these lines.

### 8.2 `minimal_cgi.conf` - Missing Closing Brace
**File:** `config/minimal_cgi.conf`
```
server {
listen 9999;
...
location /cgi-bin {
cgi_extension .sh .py;
}
                    ← Missing closing } for server block
```

**Fix:** Add the closing `}`.

### 8.3 `test.conf` - Not a Valid Server Block
**File:** `config/test.conf`
```
listen 8081
host 0.0.0.0
root ./www
index index.html
```
No `server { }` wrapper. The parser would find no server blocks and return error.

**Fix:** Wrap in a proper server block, or remove if unused.

---

## Section 9: Additional Code Issues

### 9.1 Header Parsing Bug
**File:** `Request.cpp:63`
```cpp
std::string value = line.substr(pos + 2);
```
This assumes headers always have a space after the colon (`Header: value`). If a header is `Header:value` (no space), the value will be wrong (first char skipped).

**Fix:** Use `pos + 1` and trim leading whitespace:
```cpp
std::string value = line.substr(pos + 1);
while (!value.empty() && (value[0] == ' ' || value[0] == '\t'))
    value.erase(0, 1);
```

### 9.2 Response statusCode Not Initialized
**File:** `Response.hpp:9`
```cpp
class Response {
public:
    int statusCode;  // Uninitialized!
```
The `statusCode` member is never initialized in a constructor. It could contain garbage if not explicitly set.

**Fix:** Add a constructor: `Response() : statusCode(200) {}`

### 9.3 fcntl Return Value Not Checked
**File:** `Server.cpp:253`
```cpp
fcntl(clientFd, F_SETFL, O_NONBLOCK);  // Return value ignored
```

**Fix:** Check the return value and handle errors.

### 9.4 Content-Type Always text/html
**File:** `CGI.cpp:336-337`
```cpp
res.headers["Content-Type"] = "text/html; charset=UTF-8";
```
All files are served as `text/html` regardless of their actual type. CSS, JS, images, etc. would all be served with the wrong Content-Type.

**Fix:** Implement basic MIME type detection based on file extension.

---

## Summary: Priority Fix List

### GRADE 0 Issues (Must Fix - Evaluation Fails Otherwise)

| # | Issue | File | Line |
|---|-------|------|------|
| 1 | errno checked after send() | Server.cpp | 173-184 |
| 2 | recv() error doesn't remove client | Server.cpp | 213-214 |
| 3 | Both read and write in same poll iteration | Server.cpp | 163-191 |

### CRITICAL Issues (Likely Fails Section)

| # | Issue | File |
|---|-------|------|
| 4 | error_page parsed but never stored/served | Config.cpp, Response.cpp |
| 5 | Redirect (return directive) not implemented | Config.cpp, Response.cpp |
| 6 | CGI doesn't chdir to script directory | CGI.cpp |
| 7 | CGI pipe I/O not through poll() | CGI.cpp |
| 8 | No CGI timeout (infinite loop hangs server) | CGI.cpp |
| 9 | CGI missing PATH env var | CGI.cpp |

### IMPORTANT Issues (Loses Points)

| # | Issue | File |
|---|-------|------|
| 10 | Partial sends not handled | Server.cpp |
| 11 | send() == 0 not checked | Server.cpp |
| 12 | recv() return type is int, not ssize_t | Server.cpp |
| 13 | No client timeout | Server.cpp |
| 14 | shutdown() is just exit(0) | Server.cpp |
| 15 | All files served as text/html | CGI.cpp |
| 16 | Header parsing assumes space after colon | Request.cpp |
| 17 | Response statusCode uninitialized | Response.hpp |

### MINOR Issues (Small Deductions)

| # | Issue | File |
|---|-------|------|
| 18 | Malformed default.conf | config/default.conf |
| 19 | Malformed minimal_cgi.conf | config/minimal_cgi.conf |
| 20 | Invalid test.conf format | config/test.conf |
| 21 | fcntl return value unchecked | Server.cpp |
| 22 | No duplicate port detection in config | Config.cpp |

---

## Recommended Fix Order

1. **Fix errno check** (Grade 0) - Remove all errno usage after send/recv
2. **Fix recv() client removal** (Grade 0) - Close + erase on recv error
3. **Fix one read/write per poll** (Grade 0) - Add `continue` after handlers
4. **Fix partial send handling** - Track send offset in Client
5. **Implement error_page** - Parse, store, and serve custom error pages
6. **Implement redirect** - Add `return` directive support
7. **Fix CGI** - Add chdir, PATH, poll-based pipe I/O, timeout
8. **Fix header parsing** - Handle missing space after colon
9. **Add MIME types** - Basic extension-to-content-type mapping
10. **Fix config files** - Clean up all malformed configs
11. **Fix shutdown** - Proper cleanup
12. **Add client timeout** - Prevent hanging connections
13. **Initialize Response statusCode** - Add constructor
