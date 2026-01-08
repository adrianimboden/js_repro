load("@bazel_skylib//rules:run_binary.bzl", "run_binary")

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
