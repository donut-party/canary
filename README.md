# canary

A minimal hello-world Clojure/ClojureScript library with no purpose other than
proving out the donut framework's release pipeline: GitHub Actions
test/build/deploy (see
[shared-workflows](https://github.com/donut-party/shared-workflows)) and
dough's `release` and `change land` tasks (see
[dough](https://github.com/donut-party/dough)).

``` clojure
(require '[donut.canary :as canary])
(canary/hello "world") ;; => "Hello, world!"
```
