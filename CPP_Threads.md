# Threads

**Creating thread**

```cpp
#include <iostream>
#include <thread>

void thread_fn()
{
    printf("in thread_fn\n");
}

int main()
{
    std::thread t(thread_fn);

    printf("starting thread\n");
    t.join();

    return 0;
}
```

**Starting threads in a class**

```cpp
#include <iostream>
#include <memory>
#include <thread>

class my_class {
    public:
        explicit my_class() = default;
        ~my_class() = default;

        void start_thread();

    private:
        void thread_fn();
        std::shared_ptr<std::thread> t;
};

void my_class::thread_fn()
{
    int count = 0;

    while (1) {
        printf("in thread %d\n", count);
        count ++;

        std::this_thread::sleep_for(std::chrono::seconds(1));
    }
}

void my_class::start_thread()
{
    t = std::make_shared<std::thread>(&my_class::thread_fn, this);
    t->detach();
}

int main()
{
    my_class m;

    m.start_thread();

    while (1) {
        std::this_thread::sleep_for(std::chrono::seconds(1));
    }
}
```