
# Mixed-Use Urban Optimization using Convex Quadratic Programming 
[Report](final_report.pdf)
### Abstract
Urban developments must simultaneously deliver economic productivity, livability, and
sustainability. These objectives create competing forces: increasing built floor area generates
value, but also creates congestion through traffic externalities. Policy instruments (minimum
housing share, green-area targets, office caps) further shape feasible allocations.
This report develops and solves a system-level mixed-use optimization model. The model
allocates residential, office, retail, and park space on a fixed land parcel, using a convex
quadratic program (QP). Congestion is modeled through a quadratic penalty term propor-
tional to total trip generation. All constraints are linear and realistic for urban planning.
A deterministic QP solver finds the globally optimal solution. At baseline the land
footprint, park minimum and office cap bind; the residential-share constraint is satisfied
with slack. We further present sensitivity analyses across congestion penalties (cc), green-
space targets (β), and housing/office policy constraints (α, γ). Two key insights emerge:
(1) congestion systematically shifts the build mix toward lower-trip uses; (2) green-space
mandates carry measurable economic costs.
