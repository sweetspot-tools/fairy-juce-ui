cmake_minimum_required(VERSION 3.22)

# Fairy Tapes look and feel for JUCE apps. The consumer adds JUCE (and, for the tests, Catch2) first.
if(NOT TARGET juce::juce_gui_basics)
    message(FATAL_ERROR "fairy-juce-ui: add JUCE (add_subdirectory) before this directory.")
endif()

# Homemade Apple handwriting font, in its own namespace so it never clashes with the app's BinaryData.
juce_add_binary_data(FairyJuceFonts
    NAMESPACE FairyJuceFonts
    HEADER_NAME FairyJuceFonts.h
    SOURCES assets/fonts/HomemadeApple-Regular.ttf)

add_library(fairy_juce_ui STATIC
    src/RackLookAndFeel.cpp
    src/Wear.cpp
    src/WearLayer.cpp)
add_library(fairy_juce_ui::fairy_juce_ui ALIAS fairy_juce_ui)
target_include_directories(fairy_juce_ui PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)
target_compile_definitions(fairy_juce_ui PUBLIC JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0)
target_link_libraries(fairy_juce_ui
    PUBLIC juce::juce_gui_basics
    PRIVATE FairyJuceFonts)

if(TARGET Catch2::Catch2WithMain)
    add_executable(fairy_juce_ui_tests tests/test_wear.cpp)
    target_link_libraries(fairy_juce_ui_tests PRIVATE fairy_juce_ui Catch2::Catch2WithMain)
    catch_discover_tests(fairy_juce_ui_tests)
endif()
