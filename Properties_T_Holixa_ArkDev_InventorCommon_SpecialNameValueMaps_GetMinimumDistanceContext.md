# GetMinimumDistanceContext Properties




## Properties
<table>
<tr>
<td><a href="P_Holixa_ArkDev_InventorCommon_SpecialNameValueMaps_GetMinimumDistanceContext_ClosestEntityOne">ClosestEntityOne</a></td>
<td>Object type that returns the entity on which the returned ClosestPointOne lies. This is applicable only in the case where the input EntityOne is a ComponentOccurrence (or it's proxy)</td></tr>
<tr>
<td><a href="P_Holixa_ArkDev_InventorCommon_SpecialNameValueMaps_GetMinimumDistanceContext_ClosestEntityTwo">ClosestEntityTwo</a></td>
<td>Object type that returns the entity on which the returned ClosestPointTwo lies. This is applicable only in the case where the input EntityTwo is a ComponentOccurrence (or it's proxy)</td></tr>
<tr>
<td><a href="P_Holixa_ArkDev_InventorCommon_SpecialNameValueMaps_GetMinimumDistanceContext_ClosestPointOne">ClosestPointOne</a></td>
<td>Point object that returns a transient point closest to entity one in the minimum distance measure. This point may or may not lie on entity one (but will lie on the plane or axis of entity one). If entity one is a position input (Point, Vertex, WorkPoint, etc.), the position of the input entity is returned</td></tr>
<tr>
<td><a href="P_Holixa_ArkDev_InventorCommon_SpecialNameValueMaps_GetMinimumDistanceContext_ClosestPointTwo">ClosestPointTwo</a></td>
<td>Point object that returns a transient point closest to entity two in the minimum distance measure. This point may or may not lie on entity two (but will lie on the plane or axis of entity two). If entity two is a position input (Point, Vertex, WorkPoint, etc.), the position of the input entity is returned</td></tr>
<tr>
<td><a href="P_Holixa_ArkDev_InventorCommon_SpecialNameValueMaps_GetMinimumDistanceContext_IntersectionFound">IntersectionFound</a></td>
<td>Boolean that indicates whether an intersection was found between entities one and two. If True, the method returns a value of 0</td></tr>
<tr>
<td><a href="P_Holixa_ArkDev_InventorCommon_SpecialNameValueMaps_GetMinimumDistanceContext_IntersectionPoint">IntersectionPoint</a></td>
<td>Intersection point if IntersectionFound returns true</td></tr>
<tr>
<td><a href="P_Holixa_ArkDev_InventorCommon_SpecialNameValueMaps_SpecialNameValueMap_NameValueMap">NameValueMap</a></td>
<td>Returns new Inventor.NameValueMap with all entries<br />(Inherited from <a href="T_Holixa_ArkDev_InventorCommon_SpecialNameValueMaps_SpecialNameValueMap">SpecialNameValueMap</a>)</td></tr>
</table>

## See Also


#### Reference
<a href="T_Holixa_ArkDev_InventorCommon_SpecialNameValueMaps_GetMinimumDistanceContext">GetMinimumDistanceContext Class</a>  
<a href="N_Holixa_ArkDev_InventorCommon_SpecialNameValueMaps">Holixa.ArkDev.InventorCommon.SpecialNameValueMaps Namespace</a>  
