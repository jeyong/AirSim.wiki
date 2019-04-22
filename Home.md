## 위치
 * demo_map에서 위치
   * drone : (0, 0, 250)
   * smoke : (9000, 15000, 0)
   * lat 위도 : 37.5656633 lon 경도 : 126.9783961
 * 좌표 변환
   *  GeodeticConverter
     * void geodetic2Ecef()
## settings.json
```json
{
  "SeeDocsAt": "https://github.com/Microsoft/AirSim/blob/master/docs/settings.md",
  "SettingsVersion": 1.2,
  "SimMode": "Multirotor",
  "OriginGeopoint": {
    "Latitude": 37.5656633,
    "Longitude": 126.9783961,
    "Altitude": 250
  }
}
```
## Unreal Editor 설정
 * Edit > Editor Preferences > Performance
   * 포커스 안받은 경우에도 동작하도록

## geopoint
AirSimSetting.hpp
 * origin_geopoint.initialize(origin)

PawnSimApi.cpp
 * home_geo_point_ 
   home_geo_point_ = msr::airlib::EarthUtils::nedToGeodetic(UnityUtilities::Convert_to_Vector3r(initial_state_.start_location), AirSimSettings::singleton().origin_geopoint);

SimModeBase.cpp
 * home_geopoint

SimModeBase.cpp
 * home_geopoint
   const auto& ned_transform = getGlobalNedTransform();
   const auto& pawn_ned_pos = ned_transform.toLocalNed(vehicle_pawn->GetActorLocation());
   const auto& home_geopoint= msr::airlib::EarthUtils::nedToGeodetic(pawn_ned_pos, getSettings().origin_geopoint);

