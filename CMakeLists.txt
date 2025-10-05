cmake_minimum_required(VERSION 4.0)
project(MonMoteur2D)

set(CMAKE_CXX_STANDARD 20)
set(SFML_DIR "C:/Libs/SFML-3.0.2/lib/cmake/SFML")

find_package(SFML 3 REQUIRED
        COMPONENTS Window Graphics System)

add_executable(MonMoteur2D main.cpp)

# Les cibles d'importation "SFML::" gèrent automatiquement les includes et les liens.
# C'est la façon la plus propre et recommandée de lier les librairies modernes.
target_link_libraries(MonMoteur2D PRIVATE
        SFML::Window
        SFML::Graphics
        SFML::System)
