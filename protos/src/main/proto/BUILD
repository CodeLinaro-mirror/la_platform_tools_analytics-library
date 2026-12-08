load("@com_google_protobuf//bazel:proto_library.bzl", "proto_library")
load("//tools/base/bazel:proto.bzl", "INTELLIJ_PLATFORM_PROTO_VERSION", "java_proto_library", "kotlin_proto_library", "maven_proto_library")
load("//tools/base/common:version.bzl", "BASE_VERSION")

maven_proto_library(
    name = "proto",
    srcs = glob(["*.proto"]),
    coordinates = "com.android.tools.analytics-library:protos",
    description = "Library containing protobufs for usage analytics.",
    java_exports = ["@maven//:com.google.protobuf.protobuf-java"],
    notice = "NOTICE",
    pom_name = "Android Tools Analytics Protobufs",
    proto_java_runtime_library = [],
    # ideally this should match the platform version, but the current version of
    # protobuf-java referenced above (3.22.3) is incompatible with the current
    # (newer) IntelliJ version of protoc (3.24.4).
    # protoc_version = INTELLIJ_PLATFORM_PROTO_VERSION,
    resource_strip_prefix = "tools/analytics-library/protos/src/main/proto",
    resources = [
        "analytics_enums.proto",
        "analytics_settings.proto",
        "android_cli_stats.proto",
        "google_logs_publishing.proto",
        "model_registry.proto",
        "studio_stats.proto",
    ],
    version = BASE_VERSION,
    visibility = ["//visibility:public"],
)

java_proto_library(
    name = "android_cli_proto",
    srcs = [
        "android_cli_stats.proto",
        "google_logs_publishing.proto",
    ],
    visibility = ["//tools/vendor/google/android-cli:__subpackages__"],
)

# The protos of the Android CLI metrics, for languages other than Java and Kotlin (the tests of the CLI decode its metrics uploads in
# Python).
proto_library(
    name = "android_cli_proto_lib",
    srcs = [
        "android_cli_stats.proto",
        "google_logs_publishing.proto",
    ],
    # The protos are imported by file name ("android_cli_stats.proto").
    strip_import_prefix = "/tools/analytics-library/protos/src/main/proto",
    visibility = ["//tools/vendor/google/android-cli:__subpackages__"],
)

kotlin_proto_library(
    name = "libstudio.proto",
    srcs = glob(["*.proto"]),
    protoc_version = INTELLIJ_PLATFORM_PROTO_VERSION,
    visibility = ["//visibility:public"],
)
