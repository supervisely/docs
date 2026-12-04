# Pointcloud Episodes

Point Cloud Episodes projects accept sequences of lidar frames, with or without labels and camera photos. **Auto Import** detects these formats:

* [Supervisely](../../../../data-organization/import/import/supported-formats-pointcloud-episodes/supervisely.md)
* [.PCD, .PLY, .LAS, .LAZ pointclouds](../../../../data-organization/import/import/supported-formats-pointcloud-episodes/point_clouds_episodes.md)
* [Lyft](../../../../data-organization/import/import/supported-formats-pointcloud-episodes/lyft.md)
* [nuScenes](../../../../data-organization/import/import/supported-formats-pointcloud-episodes/nuscenes.md)
* [KITTI 360](../../../../data-organization/import/import/supported-formats-pointcloud-episodes/kitti360.md)
* [SemanticKITTI](../../../../data-organization/import/import/supported-formats-pointcloud-episodes/semantic-kitti.md)
* [Seyond lidar .pcap](../../../../data-organization/import/import/supported-formats-pointcloud-episodes/seyond_pcap.md)
* [Multi-lidar recording](../../../../data-organization/import/import/supported-formats-pointcloud-episodes/multi_lidar.md): several lidars on one vehicle, with optional cameras and vehicle poses, described by one `calibration.json`. Optionally merges the lidars into one 360° point cloud per frame, refines the lidar calibration and colors the points from the cameras: see [Multi-Lidar Fusion](../../../../use-cases/automotive/multi-lidar-fusion.md).
