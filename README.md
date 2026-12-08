# Heartbeat Explorer

Load Apple Watch ECG recordings (`apple_health_export/electrocardiograms/ecg_*.csv`) and watch an illustrated heart fire in step with the trace, with heart-rate stats, a stacked-beat overlay and a Poincaré plot.

**Privacy:** everything runs in the browser. Recordings are stored only in the viewer's own browser (IndexedDB). There is no server, no analytics and no third-party requests, and the page's Content-Security-Policy (`connect-src 'none'`) stops it sending data anywhere. Not a medical device.
