cmake_minimum_required(VERSION 3.22)
project(como-criar-e-gerenciar-threads-em-c++)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(stream_writing_with_osyncstream 3x05-stream_writing_with_osynctream.cpp)
add_executable(identifying_a_thread 3x06-identifying_a_thread.cpp)
add_executable(passing_arguments 3x07-passing_arguments.cpp)
add_executable(returning_values 3x08-returning_values.cpp)
add_executable(moving_threads 3x09-moving_threads.cpp)
add_executable(checking_thread_joinable
        3x10-checking_thread_joinable.cpp)
add_executable(daemon_thread_by_detaching 3x11-daemon_thread_by_detaching.cpp)
add_executable(jthreads
        3x12-jthreads.cpp)
add_executable(jthreads_constructors_destructors
        3x13-jthreads_constructors_destructors.cpp)
add_executable(yielding_thread_execution
        3x14-yielding_thread_execution.cpp)
add_executable(thread_cancellation_with_atomic_check
        3x15-thread_cancellation_with_atomic_check.cpp)
add_executable(thread_cancellation_with_stop_token
        3x16-thread_cancellation_with_stop_token.cpp)
add_executable(catching_exceptions
        3x17-catching_exceptions.cpp)
add_executable(thread_local_storage
        3x18-thread_local_storage.cpp)
add_executable(timer
        3x19-timer.cpp)
add_executable(threads_creation
        3x01-threads_creation.cpp)
add_executable(checking_hardware_concurrency
        3x02-checking_hardware_concurrency.cpp)
add_executable(stream_writing_with_cout
        3x03-stream_writing_with_cout.cpp)
add_executable(stream_writing_with_ostringstream
        3x04-stream_writing_with_ostringstream.cpp)