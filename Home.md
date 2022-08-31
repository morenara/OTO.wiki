# Welcome to the OTO wiki!

### Code architecture:
1. init rays
1. init objects
1. run ray-tracing
1. display objects
1. display ray paths

### Pseudo-code for Ray-tracing
_**class Rays**_
```
  Properties (geometric):
    position [x,y,z]
    direction [dx,dy,dz]
    OPL [#]
    generation [0,1,2,3...]
    traced [true/false]
    next_position [x,y,z]
    *next_ray [*Rays]

  Properties (optical):
    wavelength [nm]
    power [W]

  Properties (graphical):
    linecolor [RRGGBB]
    linewidth [#]
    linetype [solid, dashed, dotted]
    alpha [100%]
    visible [true/false]

  Methods:

```
_**function ray_tracing()**_
```
  for each #ray in #ray_bundle
    [#reflect_ray,#refract_ray,#terminated] = find_next_ray(#ray)
    unless (#terminated)
      #ray_bundle.add_rays(#reflect_ray)
      #ray_bundle.add_rays(#refract_ray)
    end
  end
```
_**function find_next_ray(#ray)**_
```
  #terminated = true
  for each #optics in #optics_list
    for each #surface in #optics
      [#distance, #missed] = hit_test(#ray, #surface)
      unless (#missed)
        #candidate.add([#surface, #distance])
        #terminated = false
      end
    end
  end
  #closest_surface = find_shortest(#candidate)
  unless (#terminated)
    #reflect_ray = do_reflect(#ray, #closest_surface)
    #refract_ray = do_refract(#ray, #closest_surface)
  end
  return [#reflect_ray ,#reflect_ray, #terminated]

```

```
     [#normal_vector] = get_normal(#hit_position, #surface)
     #reflect_ray = refract(#ray, #normal_vector)
```

### whitepapers for the basic knowledge on geometry and optics.

* Calculating a surface normal
https://en.wikipedia.org/wiki/Normal_(geometry)
* Optics Book -
https://users.physics.ox.ac.uk/~ewart/Optics%20Lectures%202007.pdf
