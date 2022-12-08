## C++ API
The C++ API has 2 ways of executing your program:
1. Using the `execandwait` function
1. Using the `ScriptRunner` class

### The `execandwait` function
The `execandwait` function under the `uexec` namespace takes a null-terminated array of CLI arguments like this
```cpp
char* const arr[] = { "test.exe", nullptr };
auto result = uexec::execandwait(arr);
```
The function will find the `test.exe` executable in the file and will run execute it as a background process

The return value is an integer, if equal to -1, there is an error, else it returns 0 on success

### The `ScriptRunner` class
The `ScriptRunner` class has the following members
```cpp
class ScriptRunner
{
public:
    // Given an array, will start executing the script, will return -1 on failure
    int init(char* const* args, uint32_t size) noexcept;
    
    // Updates the buffer stream, call this with true the first time
    void update(bool bFirst = false) noexcept;
    
    // Will update the size of the buffer
    void updateBufferSize() noexcept;
    
    // Destroys the runner
    void destroy() noexcept;
    
    [[nodiscard]] bool valid() const noexcept;
    // Makes the runner reusable
    void destroyForReuse() noexcept;
    
    [[nodiscard]] bool finished() const noexcept;
    [[nodiscard]] bool startable() const noexcept;
    std::vector<uexecstring>& data() noexcept;

    // Terminates the process, use the destroy functions after calling terminate!
    void terminate() noexcept;

    // Read from STDOUT, STDIN and STDERR
    bool read(UExecStreams stream, std::string& buffer, size_t size, size_t& bytesRead) noexcept;
    
    // Write to STDOUT, STDIN and STDERR
    bool write(UExecStreams stream, std::string& buffer, size_t size, size_t& bytesWritten) noexcept;
};
```
The `init` function takes the same arguments like `execandwait` but has an additional argument of `size`. The size argument simply pre-initializes the size of the string buffer used to capture the data from the pipes. It returns the same result as `execandwait`

The `update` function updates the buffer stream. If it's the first time you run this function for this given instance, pass in `true` as an argument because updates need special initialization

The `updateBufferSize` function simply clears the buffer and reinitializes it to the buffer size

The `destroy` function simply destroys the runner, but does not reinitialize it, to do that you need to call `destroyForReuse`

The `valid` function returns a bool that you can use to check it the runner is valid

The `finished` function returns a boot that you can check it the program ended its execution, on the contrary, the `startable` function returns whether you can start a new process from the runner

The `terminate` function simply terminates the process at any point of its execution

#### Reading and writing from and to streams
You can easily read and write to the child's streams by using the `read` and `write` member functions. They look like this
```cpp
bool read(UExecStreams stream, uexecstring& buffer, size_t size, size_t& bytesRead) noexcept;
bool write(UExecStreams stream, uexecstring& buffer, size_t size, size_t& bytesWritten) noexcept;
```
They take an argument to specify the stream, the string buffer to use, the size to read, the number of bytes read/writen and returns a bool to check it it was successful

The `UExecStreams` enum defines which string to use and looks like this
```cpp
enum UExecStreams
{
    UEXEC_STREAM_STD_OUT,
    UEXEC_STREAM_STD_IN,
    UEXEC_STREAM_STD_ERR,
};
```
```

## C API
Coming soon!