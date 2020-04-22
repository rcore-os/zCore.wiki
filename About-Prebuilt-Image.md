# For LibOS
## launchpad  
```cpp
size_t reserve_size = (((info.base + info.len) / 2) + PAGE_SIZE - 1) & -PAGE_SIZE;
```
in zircon/system/lib/launchpad/launchpad.c line 464
changed like this:
```cpp
size_t reserve_size = (info.base + info.len / 2 + PAGE_SIZE - 1) & -PAGE_SIZE;
```

## process_builder  
```cpp
let reserve_size = util::page_end((info.base + info.len) / 2) - info.base;
```
in src/lib/process_builder/src/lib.rs line 802
changed like this:  
```cpp
let reserve_size = util::page_end(info.len / 2);
```
