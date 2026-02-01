#
# blitz3d - THE 3D ENGINE!
#
# entities, meshes, textures, the whole thing
#

add_library(blitz3d STATIC
    #core geometry
    geom.cpp
    frustum.cpp

    #entity system
    entity.cpp
    object.cpp
    model.cpp
    pivot.cpp

    #renderables
    camera.cpp
    light.cpp
    mirror.cpp
    listener.cpp
    sprite.cpp

    #mesh stuff
    meshmodel.cpp
    meshutil.cpp
    meshloader.cpp
    meshcollider.cpp
    surface.cpp
    brush.cpp
    texture.cpp
    cachedtexture.cpp

    #animation - bones and keyframes
    animation.cpp
    animator.cpp

    #loaders - 3ds/x/b3d/md2
    loader_3ds.cpp
    loader_b3d.cpp
    loader_x.cpp
    md2model.cpp
    md2rep.cpp
    md2norms.cpp

    #special models
    planemodel.cpp
    terrain.cpp
    terrainrep.cpp
    q3bspmodel.cpp
    q3bsprep.cpp

    #collision
    collision.cpp

    #the big one - scene management
    world.cpp

    std.cpp
)

target_include_directories(blitz3d PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(blitz3d PUBLIC config stdutil gxruntime)
