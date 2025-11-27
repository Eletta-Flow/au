if(CONFIG_AU)
  set(AU_HEADER_DIR ${PROJECT_BINARY_DIR}/include/generated/au)
  set(AU_HEADER_PATH ${AU_HEADER_DIR}/au.hh)

  add_custom_command(
    OUTPUT ${AU_HEADER_PATH}
    COMMAND ${CMAKE_COMMAND} -E make_directory ${AU_HEADER_DIR}
    COMMAND tools/bin/make-single-file --noio --no-std-format --all-units > ${AU_HEADER_PATH}
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/..
    VERBATIM
  )

  add_custom_target(au_header
      DEPENDS ${AU_HEADER_PATH}
  )
endif()
