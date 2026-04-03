# Webserv - Complete Changelog

Every change made to pass the evaluation, organized by file.

---

## 1. Server.cpp - Main Loop Rewrite (3 Grade 0 fixes + improvements)

### 1.1 GRADE 0 FIX: Removed errno check after send()

**Before (line 173-184):**
```cpp
errno = 0;  // Reset errno before the system call
ssize_t sent = send(fd, responseStr.c_str(), responseStr.size(), 0);
if (sent < 0)
{
    if (errno != EAGAIN && errno != EWOULDBLOCK)  // CHECKS ERRNO!
    {
        close(fd);
        ...
    }
}
```

**Why it fails:** The evaluation says *"If errno is checked after read/recv/write/send, the grade is 0 and the evaluation process ends now."* The code explicitly resets and checks errno after send().

**After:** Extracted into `handleClientWrite()` which uses ONLY the return value:
```cpp
ssize_t sent = send(fd, responseStr.c_str() + client.getSendOffset(), remaining, 0);
if (sent <= 0)
{
    close(fd);
    _clients.erase(fd);
    _fds.erase(_fds.begin() + i);
    return;
}
```
No errno anywhere. If send returns error, remove the client. Since POLLOUT confirmed the socket was ready, a failure means a real error.

---

### 1.2 GRADE 0 FIX: recv() error now removes client

**Before (line 213-214):**
```cpp
int bytes = recv(fd, buffer, sizeof(buffer), 0);
if (bytes <= 0)
    return;  // Client NOT removed!
```

**Why it fails:** The evaluation says *"if an error is returned, the client is removed."* When recv returns 0 (disconnect) or -1 (error), the fd stays in the poll set forever. Dead connections accumulate, leaking fds and memory.

**After:**
```cpp
ssize_t bytes = recv(fd, buffer, sizeof(buffer), 0);
if (bytes <= 0)
{
    close(fd);
    _clients.erase(fd);
    _fds.erase(_fds.begin() + i);
    return;
}
```
Also changed `int` to `ssize_t` (correct return type for recv).

---

### 1.3 GRADE 0 FIX: One read OR one write per client per poll()

**Before:** Both POLLIN and POLLOUT could be handled for the same client in the same poll iteration:
```cpp
if (!isListenSocket && (revents & POLLIN))
{
    handleClientRead(i);
    // NO continue - falls through to POLLOUT check!
}
if (!isListenSocket && (_fds[i].revents & POLLOUT))
{
    // ... send
}
```

**Why it fails:** The evaluation says *"There should be only one read or one write per client per select() (or equivalent)."* After handling a read, the code falls through and may also write in the same iteration.

**After:** Added `continue` after every handler. Restructured error handling to come first:
```cpp
// Handle errors first
if (revents & (POLLERR | POLLHUP | POLLNVAL)) { ... continue; }

// Accept new connections
if (isListenSocket && (revents & POLLIN)) { ... continue; }

// One read OR one write per client per poll() - never both
if (!isListenSocket && (revents & POLLIN)) { handleClientRead(i); continue; }
if (!isListenSocket && (revents & POLLOUT)) { handleClientWrite(i); continue; }
```

---

### 1.4 Added handleClientWrite() with partial send support

**Before:** The entire response was sent in one call. If send() returned less than the total size, remaining data was lost.

**After:** New `handleClientWrite()` function tracks send progress via `Client::_sendOffset`:
- Sends from `responseStr + sendOffset`, only `remaining` bytes
- If partial send, updates offset and waits for next POLLOUT
- If complete, closes connection
- No errno checks anywhere

---

### 1.5 Fixed shutdown() - proper cleanup instead of exit(0)

**Before:**
```cpp
void Server::shutdown() { exit(0); }
```
Called `exit()` directly, no cleanup, potential memory leak reports.

**After:**
```cpp
void Server::shutdown() {
    _running = false;
    for (size_t i = 0; i < _fds.size(); i++)
        close(_fds[i].fd);
    _fds.clear();
    _clients.clear();
    _listenSockets.clear();
}
```
Closes all sockets and clears all data structures.

---

### 1.6 Fixed fcntl return value check in acceptNewClient()

**Before:** `fcntl(clientFd, F_SETFL, O_NONBLOCK);` - return value ignored.

**After:** Checks return, closes fd and returns early on error.

---

### 1.7 handleClientRead now switches to POLLOUT only

**Before:** `_fds[j].events |= POLLOUT;` - kept POLLIN active.

**After:** `_fds[j].events = POLLOUT;` - removes POLLIN since request is complete. Also calls `client.prepareResponse()` to serialize the response once.

---

## 2. Client.hpp/cpp - Send Tracking

Added members and methods to track partial send progress:

```cpp
std::string _responseStr;  // Serialized response (built once)
size_t _sendOffset;         // How many bytes sent so far

void prepareResponse();           // Serializes _response into _responseStr
const std::string& getResponseStr() const;
size_t getSendOffset() const;
void advanceSendOffset(size_t n);
bool isSendComplete() const;
void setServerIndex(int idx);     // For potential server re-routing
```

Initialized `_sendOffset = 0` in both constructors. Updated `clear()` to reset new fields.

---

## 3. Response.hpp - Constructor

**Before:** `int statusCode;` was uninitialized. Could contain garbage if not explicitly set.

**After:** Added `Response() : statusCode(200) {}` constructor.

---

## 4. Response.cpp - Status Codes, Redirects, Error Pages

### 4.1 Added missing HTTP status codes

Added to `getReasonPhrase()`:
- 204 No Content
- 302 Found, 303 See Other, 307 Temporary Redirect, 308 Permanent Redirect
- 408 Request Timeout
- 414 URI Too Long
- 501 Not Implemented, 502 Bad Gateway, 503 Service Unavailable
- 504 Gateway Timeout, 505 HTTP Version Not Supported

### 4.2 Added redirect handling (return directive)

In `buildResponse()`, after matching a location, checks for `loc->redirect`:
```cpp
if (loc && !loc->redirect.empty())
{
    // Parses "301 /path" format or just "/path" (defaults to 301)
    res.headers["Location"] = url;
    ...
}
```
Supports both `return /path;` (301 default) and `return 302 /path;` (custom code).

### 4.3 Added custom error page serving

New `applyErrorPage()` method called on every error response:
```cpp
Response Server::applyErrorPage(Response& res, const ServerConfig& config)
{
    if (res.statusCode >= 400 && config.error_pages.count(res.statusCode))
    {
        // Reads the configured error page file
        // Replaces the default error body with the custom HTML
    }
    return res;
}
```
Every error path (404, 405, 413, 500, etc.) now calls `applyErrorPage()` before returning.

---

## 5. Config.cpp - Error Pages, Redirects, Duplicate Ports

### 5.1 Added error_page directive parsing

**Before:** `error_page` was listed as valid but never parsed. The `error_pages` map stayed empty.

**After:** Added handler in `fill_server()`:
```cpp
else if (key == "error_page") {
    std::istringstream epIss(value);
    int code;
    std::string page;
    if (epIss >> code >> page)
        serv.error_pages[code] = page;
}
```

### 5.2 Added `return` to valid location directives

**Before:** `is_valid_location_directive()` didn't include `return`. Any config with `return` was rejected as "Unknown directive".

**After:** Added `|| key == "return"` to the check. Added parsing in `fill_location()`:
```cpp
else if (key == "return") {
    loc.redirect = value;
}
```

### 5.3 Added duplicate port detection

**Before:** No detection. Two servers on the same port would attempt to bind, second would fail, and the entire server would crash.

**After:** After parsing all servers, checks for duplicate host:port combinations:
```cpp
for (size_t i = 0; i < _servers.size(); i++) {
    for (size_t j = i + 1; j < _servers.size(); j++) {
        if (_servers[i].port == _servers[j].port && _servers[i].host == _servers[j].host) {
            _errorMsg = "Duplicate server on ...";
            return 1;
        }
    }
}
```

---

## 6. CGI.cpp - chdir, PATH, poll() I/O, Timeout

### 6.1 Added chdir() to script directory

**Before:** CGI scripts ran in the server's working directory. Relative path file access in CGI scripts was broken.

**After:** Child process chdir's to the script's directory before execve:
```cpp
std::string dir = scriptPath;
size_t lastSlash = dir.rfind('/');
if (lastSlash != std::string::npos) {
    dir = dir.substr(0, lastSlash);
    scriptName = scriptPath.substr(lastSlash + 1);
    chdir(dir.c_str());
}
```
The script argument is also changed to `./scriptName` so it resolves relative to the new CWD.

### 6.2 Added PATH environment variable

**Before:** Only 5 env vars were set. Missing PATH meant `#!/usr/bin/env python3` shebangs failed because `env` couldn't find python3.

**After:** Gets PATH from parent environment and passes it to CGI:
```cpp
std::string pathEnv = "PATH=/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin";
const char* parentPath = getenv("PATH");
if (parentPath)
    pathEnv = std::string("PATH=") + parentPath;
```
Also added `SCRIPT_FILENAME` to the environment.

### 6.3 All pipe I/O now goes through poll()

**Before:** Blocking `write()` and `read()` on pipes without any poll check:
```cpp
ssize_t n = write(inPipe[1], ...);  // Blocking!
while ((bytes = read(outPipe[0], ...)) > 0)  // Blocking!
```

**Why it fails:** The evaluation says *"Writing or reading ANY file descriptor without going through the select() (or equivalent) is strictly FORBIDDEN."*

**After:** Pipes are set to non-blocking. Every read/write is preceded by a `poll()` call:
```cpp
fcntl(inPipe[1], F_SETFL, O_NONBLOCK);
fcntl(outPipe[0], F_SETFL, O_NONBLOCK);

// Write body with poll:
struct pollfd pfd;
pfd.fd = inPipe[1];
pfd.events = POLLOUT;
int pret = poll(&pfd, 1, 1000);
if (pret > 0 && (pfd.revents & POLLOUT))
    ssize_t n = write(inPipe[1], ...);

// Read output with poll:
pfd.fd = outPipe[0];
pfd.events = POLLIN;
int pret = poll(&pfd, 1, 1000);
if (pret > 0 && (pfd.revents & POLLIN))
    ssize_t bytes = read(outPipe[0], ...);
```

### 6.4 Added CGI timeout (10 seconds)

**Before:** An infinite loop CGI script would block the server forever. `waitpid()` would never return.

**After:** Tracks start time. If CGI exceeds 10 seconds:
```cpp
if (time(NULL) - startTime > CGI_TIMEOUT_MS / 1000)
{
    kill(pid, SIGKILL);
    waitpid(pid, NULL, 0);
    close pipes...
    res.statusCode = 504;
    res.body = "CGI timeout";
    return res;
}
```

### 6.5 Changed exit(1) to _exit(1) in child process

**Before:** Used `exit(1)` after failed execve. This runs atexit handlers and flushes stdio buffers from the parent.

**After:** Uses `_exit(1)` which is the correct way to exit a forked child.

### 6.6 Fixed Content-Type to use MIME type detection

**Before:** All files served as `text/html; charset=UTF-8`, even CSS, JS, images.

**After:** Uses `getMimeType(path)` based on file extension.

---

## 7. Request.cpp - Header Parsing Fix

**Before:**
```cpp
std::string value = line.substr(pos + 2);
```
Assumed headers always have a space after the colon (`Header: value`). If `Header:value` (no space), the first character of the value was skipped.

**After:**
```cpp
std::string value = line.substr(pos + 1);
while (!value.empty() && (value[0] == ' ' || value[0] == '\t'))
    value.erase(0, 1);
```
Correctly handles both `Header: value` and `Header:value` per RFC 7230 (OWS = optional whitespace).

---

## 8. Utils.cpp - MIME Type Detection

Added `getMimeType()` function that maps file extensions to Content-Type:
- `.html/.htm` -> `text/html; charset=UTF-8`
- `.css` -> `text/css`
- `.js` -> `application/javascript`
- `.json` -> `application/json`
- `.png` -> `image/png`
- `.jpg/.jpeg` -> `image/jpeg`
- `.gif` -> `image/gif`
- `.svg` -> `image/svg+xml`
- `.ico` -> `image/x-icon`
- `.txt` -> `text/plain`
- `.pdf` -> `application/pdf`
- `.woff/.woff2/.ttf` -> font types
- `.mp4` -> `video/mp4`
- `.webp` -> `image/webp`
- default -> `application/octet-stream`

---

## 9. Server.hpp - New Declarations

- Added `handleClientWrite(size_t i)` - handles sending responses with partial send support
- Added `applyErrorPage(Response& res, const ServerConfig& config)` - applies custom error pages

---

## 10. Config Files Fixed

### default.conf
- Removed `ok man` (random invalid text on line 13)
- Removed `coucoucacao;` (invalid directive on line 15)
- Changed `root /var/www/html` to `root ./www` (relative paths)
- Removed `cgi_path /usr/bin/python` (let shebangs handle interpreter selection)
- Added proper `return 301 /;` redirect in location /redirect
- All error_page directives now work (parsed and served)

### minimal_cgi.conf
- Added missing closing `}` for the server block
- Added proper location `/` with methods
- Added `root` and methods to `/cgi-bin` location

### test.conf
- Wrapped bare directives in a proper `server { }` block
- Added `location /` with methods

---

## 11. New Files

### www/404.html
Custom 404 error page served when `error_page 404 /404.html;` is configured.

### www/500.html
Custom 500 error page served when `error_page 500 /500.html;` is configured.

---

## Test Results

All evaluation criteria verified:

| Test | Expected | Result |
|------|----------|--------|
| GET / | 200 | 200 |
| GET /nonexistent | 404 + custom page | 404 + custom page |
| POST upload | 201 | 201 |
| DELETE nonexistent | 404 | 404 |
| PATCH (unknown) | 405 | 405 |
| Redirect | 301 | 301 |
| Server 2 hostname | 200 | 200 |
| Body too large | 413 | 413 |
| CGI Python GET | 200 | 200 |
| CGI Python POST | 200 | 200 |
| CGI Shell GET | 200 | 200 |
| Directory listing | 200 | 200 |
| Method not allowed | 405 | 405 |
| Duplicate port config | Error | Error |
| No errno after send | Clean | Clean |
| Client removed on recv error | Yes | Yes |
| One read/write per poll | Yes | Yes |
| All I/O through poll | Yes | Yes |
