cmake_minimum_required(VERSION 3.21)
project(CXOS2Emulator VERSION 0.1.0 LANGUAGES C)

include(CTest)
set(_cx_frontend_dir "${CMAKE_CURRENT_SOURCE_DIR}/dep/xxemul")
if(NOT EXISTS "${_cx_frontend_dir}/cmake/NativeFrontend.cmake")
    set(_cx_frontend_dir "${CMAKE_CURRENT_SOURCE_DIR}/../_mylibs/xxemul")
endif()
set(CX_EMULATOR_DIR "${_cx_frontend_dir}" CACHE PATH "Directory containing the shared CXEmulator front end")
unset(_cx_frontend_dir)
include("${CX_EMULATOR_DIR}/cmake/NativeFrontend.cmake")
cx_native_frontends(CXOS2Emulator os2 os2 x86)
target_compile_definitions(CXOS2Emulator_guest INTERFACE CX_NATIVE_OS2=1)

set(vio_test_source "${CX_RETRO_LIBRARIES}/xxemul/tests/test_os2_vio_ansi.c")
if(BUILD_TESTING AND EXISTS "${vio_test_source}")
    add_executable(CXOS2EmulatorVioAnsiTests "${vio_test_source}")
    add_test(NAME CXOS2Emulator.VioAnsi COMMAND CXOS2EmulatorVioAnsiTests)
endif()

set(lx_test_source "${CX_RETRO_LIBRARIES}/xxemul/tests/test_os2_lx.c")
set(resource_test_source "${CX_RETRO_LIBRARIES}/xxemul/tests/test_os2_resources.c")
set(menu_test_source "${CX_RETRO_LIBRARIES}/xxemul/tests/test_os2_menu.c")
if(BUILD_TESTING AND EXISTS "${menu_test_source}")
    add_executable(CXOS2EmulatorMenuTests "${menu_test_source}")
    target_link_libraries(CXOS2EmulatorMenuTests PRIVATE xxemul::xxemul)
    add_test(NAME CXOS2Emulator.Menu COMMAND CXOS2EmulatorMenuTests)
endif()
if(BUILD_TESTING AND EXISTS "${resource_test_source}")
    add_executable(CXOS2EmulatorResourceTests "${resource_test_source}")
    target_link_libraries(CXOS2EmulatorResourceTests PRIVATE xxemul::xxemul)
    add_test(NAME CXOS2Emulator.Resources COMMAND CXOS2EmulatorResourceTests)
endif()
set(module_file_test_source "${CX_RETRO_LIBRARIES}/xxemul/tests/test_os2_module_file.c")
if(BUILD_TESTING AND EXISTS "${module_file_test_source}")
    add_executable(CXOS2EmulatorModuleFileTests "${module_file_test_source}")
    target_link_libraries(CXOS2EmulatorModuleFileTests PRIVATE xxemul::xxemul)
    file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/os2-module-file-test")
    add_test(NAME CXOS2Emulator.ModuleFile COMMAND CXOS2EmulatorModuleFileTests "${CMAKE_CURRENT_BINARY_DIR}/os2-module-file-test")
endif()
if(BUILD_TESTING AND EXISTS "${lx_test_source}")
    add_executable(CXOS2EmulatorLXTests "${lx_test_source}")
    target_link_libraries(CXOS2EmulatorLXTests PRIVATE xxemul::xxemul cdisasm::cdisasm xxfclib::xxfclib)
    add_test(NAME CXOS2Emulator.LX COMMAND CXOS2EmulatorLXTests)
endif()

set(import_test_source "${CX_RETRO_LIBRARIES}/xxemul/tests/test_os2_imports.c")
if(BUILD_TESTING AND EXISTS "${import_test_source}")
    add_executable(CXOS2EmulatorImportTests "${import_test_source}")
    target_link_libraries(CXOS2EmulatorImportTests PRIVATE xxemul::xxemul)
    add_test(NAME CXOS2Emulator.Imports COMMAND CXOS2EmulatorImportTests)
endif()

set(comm_test_source "${CX_RETRO_LIBRARIES}/xxemul/tests/test_os2_comm.c")
if(BUILD_TESTING AND EXISTS "${comm_test_source}")
    add_executable(CXOS2EmulatorCommTests "${comm_test_source}")
    target_link_libraries(CXOS2EmulatorCommTests PRIVATE xxemul::xxemul)
    add_test(NAME CXOS2Emulator.Comm COMMAND CXOS2EmulatorCommTests)
endif()

set(country_test_source "${CX_RETRO_LIBRARIES}/xxemul/tests/test_os2_country.c")
if(BUILD_TESTING AND EXISTS "${country_test_source}")
    add_executable(CXOS2EmulatorCountryTests "${country_test_source}")
    target_link_libraries(CXOS2EmulatorCountryTests PRIVATE xxemul::xxemul)
    add_test(NAME CXOS2Emulator.Country COMMAND CXOS2EmulatorCountryTests)
endif()

set(suballoc_test_source "${CX_RETRO_LIBRARIES}/xxemul/tests/test_os2_suballoc.c")
if(BUILD_TESTING AND EXISTS "${suballoc_test_source}")
    add_executable(CXOS2EmulatorSuballocTests "${suballoc_test_source}")
    target_link_libraries(CXOS2EmulatorSuballocTests PRIVATE xxemul::xxemul)
    add_test(NAME CXOS2Emulator.Suballoc COMMAND CXOS2EmulatorSuballocTests)
endif()

set(profile_test_source "${CX_RETRO_LIBRARIES}/xxemul/tests/test_os2_profile.c")
if(BUILD_TESTING AND EXISTS "${profile_test_source}")
    add_executable(CXOS2EmulatorProfileTests "${profile_test_source}")
    target_link_libraries(CXOS2EmulatorProfileTests PRIVATE xxemul::xxemul)
    add_test(NAME CXOS2Emulator.Profile COMMAND CXOS2EmulatorProfileTests)
endif()

set(import16_test_source "${CX_RETRO_LIBRARIES}/xxemul/tests/test_os2_16imports.c")
if(BUILD_TESTING AND EXISTS "${import16_test_source}")
    add_executable(CXOS2Emulator16ImportTests "${import16_test_source}")
    target_link_libraries(CXOS2Emulator16ImportTests PRIVATE xxemul::xxemul cdisasm::cdisasm xxfclib::xxfclib)
    add_test(NAME CXOS2Emulator.Imports16 COMMAND CXOS2Emulator16ImportTests)
endif()

set(pm_test_source "${CX_RETRO_LIBRARIES}/xxemul/tests/test_os2_pm.c")
if(BUILD_TESTING AND EXISTS "${pm_test_source}")
    add_executable(CXOS2EmulatorPMTests "${pm_test_source}")
    target_link_libraries(CXOS2EmulatorPMTests PRIVATE xxemul::xxemul)
    add_test(NAME CXOS2Emulator.PM COMMAND CXOS2EmulatorPMTests)
endif()

if(BUILD_TESTING)
    find_program(WCL386_EXECUTABLE wcl386)
    if(WCL386_EXECUTABLE)
        add_test(NAME CXOS2Emulator.Files COMMAND "${CMAKE_COMMAND}"
            "-DWCL=${WCL386_EXECUTABLE}" "-DEMULATOR=$<TARGET_FILE:CXOS2Emulator>"
            "-DSOURCE=${CMAKE_CURRENT_SOURCE_DIR}/tests/files_guest.c"
            -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/run_guest.cmake")
        add_test(NAME CXOS2Emulator.Queues COMMAND "${CMAKE_COMMAND}"
            "-DWCL=${WCL386_EXECUTABLE}" "-DEMULATOR=$<TARGET_FILE:CXOS2Emulator>"
            "-DSOURCE=${CMAKE_CURRENT_SOURCE_DIR}/tests/queue_guest.c"
            -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/run_guest.cmake")
        add_test(NAME CXOS2Emulator.Execution COMMAND "${CMAKE_COMMAND}"
            "-DWCL=${WCL386_EXECUTABLE}" "-DEMULATOR=$<TARGET_FILE:CXOS2Emulator>"
            "-DSOURCE=${CMAKE_CURRENT_SOURCE_DIR}/tests/exec_guest.c"
            -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/run_guest.cmake")
        add_test(NAME CXOS2Emulator.Services COMMAND "${CMAKE_COMMAND}"
            "-DWCL=${WCL386_EXECUTABLE}" "-DEMULATOR=$<TARGET_FILE:CXOS2Emulator>"
            "-DSOURCE=${CMAKE_CURRENT_SOURCE_DIR}/tests/services_guest.c"
            -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/run_guest.cmake")
        add_test(NAME CXOS2Emulator.Threads COMMAND "${CMAKE_COMMAND}"
            "-DWCL=${WCL386_EXECUTABLE}" "-DEMULATOR=$<TARGET_FILE:CXOS2Emulator>"
            "-DSOURCE=${CMAKE_CURRENT_SOURCE_DIR}/tests/thread_guest.c"
            -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/run_guest.cmake")
    endif()
endif()
