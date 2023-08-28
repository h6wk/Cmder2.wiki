1) Genrule target to generate puml and svg

```
# genrule(
#     name = "generate_puml_file",
#     # srcs = [
#     #     "//workspace:library_headers"
#     # ],
#     srcs = glob(["**/*.h"]),

#     # srcs = glob([
#     #     "*.h",
#     # ]),
#     outs = ["classdiagram.puml"],
#     #cmd = "hpp2plantuml -i \"$(locations //workspace:library_headers)\" -o $(location classdiagram.puml)",
#     #cmd = "cp workspace/tools/Logger.h $(OUTS)"
#     cmd = "hpp2plantuml -i $(SRCS) -o $(location classdiagram.puml)",
#     #cmd = "hpp2plantuml -i \"**/*.h\" -o $(@)",
# )

# genrule(
#     name = "generate_svg_file",
#     srcs = ["classdiagram.puml"],
#     outs = ["classdiagram.svg"],
#     cmd = "java  -jar /root/plantuml-1.2023.10.jar  -tsvg -I $(location classdiagram.puml)",
# )
```


2. Private constructore + std::make_shared<> (C++20) ?

3. pthread_setname_np(pthread_self(), "TH_MAIN"); 


IDEAS:

    Threadpool docu
    - https://www.cnblogs.com/sinkinben/p/16064857.html
    - https://blog.eiler.eu/posts/20210512/
    - https://github.com/mtrebi/thread-pool

    Coroutine
    - https://blog.eiler.eu/posts/20210512/
    - https://www.scs.stanford.edu/~dm/blog/c++-coroutines.html

    Bazelisk
    - https://github.com/bazelbuild/bazelisk/releases
    - https://github.com/bazelbuild/bazelisk/blob/master/README.md
    
