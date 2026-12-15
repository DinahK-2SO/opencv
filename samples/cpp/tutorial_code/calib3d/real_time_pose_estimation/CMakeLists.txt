set(sample_dir ${CMAKE_CURRENT_SOURCE_DIR}/tutorial_code/calib3d/real_time_pose_estimation/src/)
set(target example_tutorial_)

set(sample_pnplib
        ${sample_dir}ModelRegistration.cpp
        ${sample_dir}Mesh.cpp
        ${sample_dir}Model.cpp
        ${sample_dir}PnPProblem.cpp
        ${sample_dir}Utils.cpp
        ${sample_dir}RobustMatcher.cpp
)

ocv_include_modules_recurse(${OPENCV_CPP_SAMPLES_REQUIRED_DEPS})

if(WIN32 AND CV_CLANG_CL AND BUILD_SHARED_LIBS AND BUILD_opencv_world AND CMAKE_GENERATOR STREQUAL "Ninja"
    AND CMAKE_BUILD_TYPE STREQUAL "Release")
  add_library(${target}pnp_objects OBJECT ${sample_pnplib})
  ocv_target_link_libraries(${target}pnp_objects PRIVATE ${OPENCV_LINKER_LIBS} ${OPENCV_CPP_SAMPLES_REQUIRED_DEPS})
  set(sample_pnplib $<TARGET_OBJECTS:${target}pnp_objects>)
endif()

add_executable( ${target}pnp_registration ${sample_dir}main_registration.cpp ${sample_pnplib} )
add_executable( ${target}pnp_detection ${sample_dir}main_detection.cpp ${sample_pnplib} )

ocv_target_link_libraries(${target}pnp_registration PRIVATE ${OPENCV_LINKER_LIBS} ${OPENCV_CPP_SAMPLES_REQUIRED_DEPS})
ocv_target_link_libraries(${target}pnp_detection PRIVATE ${OPENCV_LINKER_LIBS} ${OPENCV_CPP_SAMPLES_REQUIRED_DEPS})
