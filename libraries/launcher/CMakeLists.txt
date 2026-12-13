cmake_minimum_required(VERSION 3.15)
project(launcher Java)
find_package(Java 1.7 REQUIRED COMPONENTS Development)

include(UseJava)
set(CMAKE_JAVA_JAR_ENTRY_POINT org.Minecraft-Instance-Launcher.EntryPoint)
set(CMAKE_JAVA_COMPILE_FLAGS -target 7 -source 7)

set(SRC
    org/Minecraft-Instance-Launcher/EntryPoint.java
    org/Minecraft-Instance-Launcher/launcher/Launcher.java
    org/Minecraft-Instance-Launcher/launcher/impl/AbstractLauncher.java
    org/Minecraft-Instance-Launcher/launcher/impl/StandardLauncher.java
    org/Minecraft-Instance-Launcher/exception/ParameterNotFoundException.java
    org/Minecraft-Instance-Launcher/exception/ParseException.java
    org/Minecraft-Instance-Launcher/utils/Parameters.java
    org/Minecraft-Instance-Launcher/utils/ReflectionUtils.java
    org/Minecraft-Instance-Launcher/utils/logging/Level.java
    org/Minecraft-Instance-Launcher/utils/logging/Log.java
    org/Minecraft-Instance-Launcher/legacy/LegacyProxy.java
)

set(LEGACY_SRC
    legacy/org/Minecraft-Instance-Launcher/legacy/LegacyFrame.java
    legacy/org/Minecraft-Instance-Launcher/legacy/LegacyLauncher.java
    legacy/org/Minecraft-Instance-Launcher/legacy/fix/online/Handler.java
    legacy/org/Minecraft-Instance-Launcher/legacy/fix/online/OnlineFixes.java
    legacy/org/Minecraft-Instance-Launcher/legacy/fix/online/OnlineModeFix.java
    legacy/org/Minecraft-Instance-Launcher/legacy/fix/online/SkinFix.java
    legacy/org/Minecraft-Instance-Launcher/legacy/utils/Base64.java
    legacy/org/Minecraft-Instance-Launcher/legacy/utils/api/MojangApi.java
    legacy/org/Minecraft-Instance-Launcher/legacy/utils/api/Texture.java
    legacy/org/Minecraft-Instance-Launcher/legacy/utils/json/JsonParseException.java
    legacy/org/Minecraft-Instance-Launcher/legacy/utils/json/JsonParser.java
    legacy/org/Minecraft-Instance-Launcher/legacy/utils/url/ByteArrayUrlConnection.java
    legacy/org/Minecraft-Instance-Launcher/legacy/utils/url/UrlUtils.java
    legacy/net/minecraft/Launcher.java
    legacy/org/Minecraft-Instance-Launcher/legacy/LegacyProxy.java
)

add_jar(NewLaunch ${SRC})
add_jar(NewLaunchLegacy ${LEGACY_SRC} INCLUDE_JARS NewLaunch)
install_jar(NewLaunch "${JARS_DEST_DIR}")
install_jar(NewLaunchLegacy "${JARS_DEST_DIR}")
