load("@rules_rust//rust:defs.bzl", "rust_test", "rust_library")

package(default_visibility = ["//visibility:public"])

rust_test(
    name = "rust_test",
    srcs = glob(["**/*.rs"]),
    crate_root = "main.rs",
)
