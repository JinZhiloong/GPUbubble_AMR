[← GPUbubble_AMR](README.md)

# Single-bubble rise

Each simulation follows one air bubble rising in initially still water. Initial bubble diameters range from 1 to 5 mm.

## A moving interface and its mesh

[![A 3 mm bubble rising in water alongside a vertical section of the moving adaptive mesh](media/single-bubble-amr.gif)](media/single-bubble-amr.mp4)

The view follows a 3 mm air bubble in water. The orange cells mark the finest part of the mesh. [Full video](media/single-bubble-amr.mp4)

## Bubble shape and local refinement

![Three-dimensional interfaces and vertical mesh sections in ten separate air–water simulations](media/interfaces-and-mesh.png)

Each panel shows a separate simulation. Both views use the initial bubble diameter as the length scale.

## Rise velocity over time

[![Rise velocity versus dimensionless time for ten initial bubble diameters from 1 to 5 mm](media/velocity.png)](media/velocity.png)

## Mean rise velocity

<p align="center">
  <a href="media/mean-rise-velocity.png"><img src="media/mean-rise-velocity.png" width="640" alt="Mean rise velocity versus initial bubble diameter for GPUbubble_AMR, Clift et al. (1978) and Duineveld (1995)"></a>
</p>

Blue circles show the simulated mean rise velocity for each bubble diameter. The black line shows the [Clift et al. (1978)](https://books.google.com/books/about/Bubbles_Drops_and_Particles.html?id=UUrOmD8niUQC) reference curve for air bubbles in clean water. The triangles show [Duineveld’s measurements (1995)](https://doi.org/10.1017/S0022112095001546), digitized from [van den Heuvel (2023), Fig. 2.15](https://essay.utwente.nl/fileshare/file/97212/van%20den%20Heuvel_MA_ET.pdf#page=36).

## Rise paths

[![Three-dimensional rise paths and horizontal projections of the main bubble for ten initial diameters](media/trajectories.png)](media/trajectories.png)

The upper row magnifies lateral motion. The lower row shows each path from above with equal horizontal scales.

[← Back to the bubble swarm](README.md)
