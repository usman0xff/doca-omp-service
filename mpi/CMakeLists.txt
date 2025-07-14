cmake_minimum_required(VERSION 3.0.0)

EXECUTE_PROCESS( COMMAND uname -m COMMAND tr -d '\n' OUTPUT_VARIABLE ARCH )
message( STATUS "Architecture: ${ARCH}" )
if( ${ARCH} STREQUAL "x86_64" )
	set(DOCA_PATH "/global/software/rocky-9.x86_64/modules/tools/doca/2.0.2/opt/mellanox/doca" CACHE PATH "doca path")
	set(MPI_PATH "/global/scratch/users/uthmanhere/ompi_remote_x86_64/install"                 CACHE PATH "mpi  path")
else()
	set(DOCA_PATH "/global/software/rocky-9.aarch64/modules/tools/doca/2.0.2/opt/mellanox/doca/" CACHE PATH "doca path")
	set(MPI_PATH "/global/scratch/users/uthmanhere/ompi/ompi_aarch64/install"                    CACHE PATH "mpi  path")
endif()
message( STATUS "DOCA: ${DOCA_PATH}" )



project(docaservice)

set(CMAKE_C_COMPILER "armclang")
set(CMAKE_C_FLAGS "-O1 -ldl -fopenmp")

set(CMAKE_SKIP_RPATH TRUE)
add_definitions(-w)

add_executable(
	doca-omp-service
	doca-omp-service.c
)

target_include_directories(
	doca-omp-service PRIVATE
	${DOCA_PATH}/include
	${MPI_PATH}/include
)

target_link_libraries(
	doca-omp-service PRIVATE
	elf
	ffi
	pthread
	${DOCA_PATH}/lib64/libdoca_dma.so
	${DOCA_PATH}/lib64/libdoca_common.so
	${DOCA_PATH}/lib64/libdoca_comm_channel.so
	${MPI_PATH}/lib/libmpi.so
)
