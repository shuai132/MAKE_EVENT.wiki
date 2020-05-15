Welcome to the MAKE_EVENT wiki!

* 不同的事件使用不同的ID类型，用于避免写错，从而误删其他事件。原理如下：
```cpp
#include <cstdio>

template<typename T>
struct make_id {
    make_id(T value) : value(value) {}
    T value;
    make_id operator++() {
        value++;
        return *this;
    }
    bool operator==(const make_id& other) const {
        return value == other.value;
    }
};

using ID1_t = make_id<unsigned int>;
using ID2_t = make_id<int>;

void test(ID1_t) {
    printf("hello\n");
};

int main() {
    ID1_t id1 = 1;
    ID2_t id2 = 2;

    test(id1);
    // 阻止
    test(id2);

    return 0;
}
```