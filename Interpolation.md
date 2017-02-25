when interpolating, it is interesting to see
if a point is on one of the interpolated components
but does not evaluate to zero. So we might need a property
`isOnInterpolatedComponents` 
(and in the experiment we watch both properties `isZeroAt` and `isOnInterpolatedComponents`)
If we get a  `(false,true)`, we are not finished.
 
- Strategy improvement: it might happen, that in case the lifts are too short, our components are too small and there are too many ones? Strategy: if several components have exatly the same points on them, do a component merge.
Check if that can happen at all.

-Stragegy: if all points on one component are a subset of points on another one, we are not done => increase
the monomial degree and the lift precision for the bigger component. Also track an "we are certainly not done" state in the interpolator (or blackbox) in `decompositionCertainlyIncomplete` . The user may ask for that info.
Same for Experiment: if we had ran an experiment and asked for componentsAt property, we might have an estimate 
for the number of components, or ComponentRankAt-VarietyRankAt (rankDefectAt) (for smooth points). Also if we
have points with no componentAt result and at the same time evaluet to zero, we are not done.





