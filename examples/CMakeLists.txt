SUBDIRS( HelloWorld BasicDemo)
IF(BUILD_BULLET3)
	# ExampleBrowser requires OpenGL3 support
	IF(BUILD_OPENGL3_DEMOS)
		SUBDIRS( ExampleBrowser RobotSimulator ThirdPartyLibs/Gwen TwoJoint )
	ENDIF(BUILD_OPENGL3_DEMOS)
	SUBDIRS( SharedMemory ThirdPartyLibs/BussIK ThirdPartyLibs/clsocket OpenGLWindow )
ENDIF()

IF(BUILD_PYBULLET)
	SUBDIRS(pybullet)
ENDIF(BUILD_PYBULLET)
