cmake_minimum_required(VERSION 3.10)
project(YouTubePlaylistDownloader)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
include_directories(${CMAKE_SOURCE_DIR}/json/include)
add_executable(yt_playlist_downloader main.cpp)
