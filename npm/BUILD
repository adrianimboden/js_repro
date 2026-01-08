load("@bazel_skylib//rules:run_binary.bzl", "run_binary")
load("@npm_deps//:defs.bzl", "npm_link_all_packages")
load("@npm_deps//npm:prettier/package_json.bzl", prettier_pkg = "bin")

npm_link_all_packages(
    name = "node_modules",
)

prettier_pkg.prettier_binary(
    name = "prettier_bin",
    env = {"BAZEL_BINDIR": "."},
    visibility = ["//visibility:public"],
)

genrule(
    name = "use_prettier_genrule",
    srcs = ["test.js"],
    outs = ["test_formatted_genrule.js"],
    cmd = "$(location //npm:prettier_bin) --stdin-filepath test.js < $(location test.js) > $(location test_formatted_genrule.js)",
    tools = ["//npm:prettier_bin"],
)

run_binary(
    name = "use_prettier_run_binary",
    srcs = [
        "test.js",
        "//npm:prettier_bin",
    ],
    outs = ["test_formatted_run_binary.js"],
    args = [
        "bash",
        "-c",
        "$(location //npm:prettier_bin) --stdin-filepath test.js < $(location test.js) > $(location test_formatted_run_binary.js)",
    ],
    tool = "//:shell",
)
