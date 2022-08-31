# Welcome to the OTO wiki!

### Code architecture:
1. init rays
1. init objects
1. run ray-tracing
1. display objects
1. display ray paths

### Pseudo-code for Ray-tracing
_**function ray_tracing()**_
```
  for each #ray in #ray_bundle
    [#reflect_ray,#refract_ray,#terminated] = find_next_ray(#ray)
    unless (#terminated)
      add_rays(#reflect_ray)
      add_rays(#refract_ray)
    end
  end
```
_**function find_next_ray(#ray)**_
```
  for each #object in #object_list
    for each #surface in #object
      [#hit_position, #missed] = hit_test(#ray, #surface)
      unless (#missed)
      end
    end
    for each #position in #candidate_position

    end
       [#normal_vector] = get_normal(#hit_position, #surface)
        #reflect_ray = refract(#ray, #normal_vector)

  end
```

### whitepapers for the basic knowledge on geometry and optics.

* Calculating a surface normal
https://en.wikipedia.org/wiki/Normal_(geometry)
* Optics Book -
https://users.physics.ox.ac.uk/~ewart/Optics%20Lectures%202007.pdf
