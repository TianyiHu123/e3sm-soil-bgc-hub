# Full training and protected final-test metrics

December 21, 2026 standardized evaluation of the unchanged frozen release; end-to-end predicted upstream inputs, parent ELM reference. Scores pool member–time pairs within each site/output/resolution. C/N uses physical member pairs. Training and protected final test are distinct. See the [release report](README.md) for calendar, masks, sample populations and definitions; the [CSV](standardized/training_test_metrics.csv) retains full precision. No undefined scores occur in these populations.

## Actual training: 819 members per site

| Site | Output | Resolution | Units | Valid samples | Predictive R² | RMSE | d_r | KGE (2009) | Pearson r |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| ABBY | TOTSOMC | member | g C m-2 | 819 | 0.987836 | 3047.63 | 0.95824 | 0.969053 | 0.994218 |
| ABBY | TOTSOMN | member | g N m-2 | 819 | 0.989492 | 283.264 | 0.960656 | 0.967744 | 0.995108 |
| ABBY | GPP | hourly | g C m-2 day-1 | 49631400 | 0.969481 | 2.25505 | 0.942958 | 0.97691 | 0.984625 |
| ABBY | GPP | daily | g C m-2 day-1 | 2067975 | 0.984253 | 0.839999 | 0.947535 | 0.978859 | 0.992167 |
| ABBY | SR | hourly | g C m-2 day-1 | 49631400 | 0.947317 | 0.301643 | 0.892594 | 0.96571 | 0.973513 |
| ABBY | SR | daily | g C m-2 day-1 | 2067975 | 0.958094 | 0.264318 | 0.903313 | 0.972683 | 0.979035 |
| JERC | TOTSOMC | member | g C m-2 | 819 | 0.988957 | 2976.45 | 0.961182 | 0.960092 | 0.99509 |
| JERC | TOTSOMN | member | g N m-2 | 819 | 0.991426 | 262.351 | 0.964748 | 0.969674 | 0.996057 |
| JERC | GPP | hourly | g C m-2 day-1 | 49631400 | 0.950181 | 3.31502 | 0.93409 | 0.947355 | 0.975007 |
| JERC | GPP | daily | g C m-2 day-1 | 2067975 | 0.93488 | 1.5528 | 0.895985 | 0.915675 | 0.9681 |
| JERC | SR | hourly | g C m-2 day-1 | 49631400 | 0.93283 | 0.506821 | 0.875977 | 0.939474 | 0.966233 |
| JERC | SR | daily | g C m-2 day-1 | 2067975 | 0.949865 | 0.426172 | 0.891383 | 0.946818 | 0.97513 |
| OSBS | TOTSOMC | member | g C m-2 | 819 | 0.986974 | 3065.65 | 0.960324 | 0.971073 | 0.993719 |
| OSBS | TOTSOMN | member | g N m-2 | 819 | 0.987847 | 296.03 | 0.962841 | 0.973162 | 0.994121 |
| OSBS | GPP | hourly | g C m-2 day-1 | 49631400 | 0.940586 | 3.5646 | 0.929103 | 0.948132 | 0.969914 |
| OSBS | GPP | daily | g C m-2 day-1 | 2067975 | 0.913893 | 1.62792 | 0.873623 | 0.905184 | 0.956872 |
| OSBS | SR | hourly | g C m-2 day-1 | 49631400 | 0.925623 | 0.439748 | 0.870328 | 0.930516 | 0.962694 |
| OSBS | SR | daily | g C m-2 day-1 | 2067975 | 0.942888 | 0.374666 | 0.885235 | 0.939074 | 0.971743 |
| SOAP | TOTSOMC | member | g C m-2 | 819 | 0.985008 | 4072.23 | 0.954643 | 0.95161 | 0.993353 |
| SOAP | TOTSOMN | member | g N m-2 | 819 | 0.984464 | 414.461 | 0.955794 | 0.944562 | 0.9934 |
| SOAP | GPP | hourly | g C m-2 day-1 | 49631400 | 0.95909 | 2.03138 | 0.92764 | 0.968587 | 0.97934 |
| SOAP | GPP | daily | g C m-2 day-1 | 2067975 | 0.964509 | 1.04184 | 0.916646 | 0.97182 | 0.982119 |
| SOAP | SR | hourly | g C m-2 day-1 | 49631400 | 0.901546 | 0.312497 | 0.839633 | 0.936202 | 0.949985 |
| SOAP | SR | daily | g C m-2 day-1 | 2067975 | 0.921225 | 0.261039 | 0.853851 | 0.948455 | 0.960311 |

## Protected final test: 205 members per site

| Site | Output | Resolution | Units | Valid samples | Predictive R² | RMSE | d_r | KGE (2009) | Pearson r |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| ABBY | TOTSOMC | member | g C m-2 | 205 | 0.853502 | 9262.83 | 0.857065 | 0.843133 | 0.927474 |
| ABBY | TOTSOMN | member | g N m-2 | 205 | 0.872798 | 863.386 | 0.873862 | 0.841887 | 0.939285 |
| ABBY | GPP | hourly | g C m-2 day-1 | 12423000 | 0.939419 | 3.12793 | 0.930872 | 0.964117 | 0.969406 |
| ABBY | GPP | daily | g C m-2 day-1 | 517625 | 0.929966 | 1.7488 | 0.92337 | 0.956198 | 0.964551 |
| ABBY | SR | hourly | g C m-2 day-1 | 12423000 | 0.750823 | 0.643893 | 0.813426 | 0.84863 | 0.86914 |
| ABBY | SR | daily | g C m-2 day-1 | 517625 | 0.75557 | 0.627279 | 0.821106 | 0.852054 | 0.871859 |
| JERC | TOTSOMC | member | g C m-2 | 205 | 0.829351 | 10784.6 | 0.864188 | 0.845748 | 0.912109 |
| JERC | TOTSOMN | member | g N m-2 | 205 | 0.824316 | 1095.17 | 0.870924 | 0.820681 | 0.911798 |
| JERC | GPP | hourly | g C m-2 day-1 | 12423000 | 0.91355 | 4.32656 | 0.922434 | 0.939231 | 0.955804 |
| JERC | GPP | daily | g C m-2 day-1 | 517625 | 0.837897 | 2.41704 | 0.864131 | 0.883914 | 0.915396 |
| JERC | SR | hourly | g C m-2 day-1 | 12423000 | 0.734318 | 1.00403 | 0.810073 | 0.790008 | 0.860077 |
| JERC | SR | daily | g C m-2 day-1 | 517625 | 0.74134 | 0.965972 | 0.822212 | 0.79098 | 0.864446 |
| OSBS | TOTSOMC | member | g C m-2 | 205 | 0.817838 | 10409.9 | 0.867059 | 0.866551 | 0.904513 |
| OSBS | TOTSOMN | member | g N m-2 | 205 | 0.856357 | 923.94 | 0.881325 | 0.860486 | 0.927106 |
| OSBS | GPP | hourly | g C m-2 day-1 | 12423000 | 0.925101 | 3.98663 | 0.925331 | 0.942473 | 0.961835 |
| OSBS | GPP | daily | g C m-2 day-1 | 517625 | 0.862394 | 2.01449 | 0.857517 | 0.879726 | 0.929031 |
| OSBS | SR | hourly | g C m-2 day-1 | 12423000 | 0.768088 | 0.767153 | 0.822307 | 0.819946 | 0.879568 |
| OSBS | SR | daily | g C m-2 day-1 | 517625 | 0.777279 | 0.731749 | 0.834557 | 0.823813 | 0.885027 |
| SOAP | TOTSOMC | member | g C m-2 | 205 | 0.799552 | 14066.6 | 0.839054 | 0.77113 | 0.903758 |
| SOAP | TOTSOMN | member | g N m-2 | 205 | 0.835239 | 1275.16 | 0.852155 | 0.815552 | 0.919305 |
| SOAP | GPP | hourly | g C m-2 day-1 | 12423000 | 0.921688 | 2.78255 | 0.913019 | 0.957092 | 0.960406 |
| SOAP | GPP | daily | g C m-2 day-1 | 517625 | 0.906399 | 1.66673 | 0.890156 | 0.951709 | 0.952973 |
| SOAP | SR | hourly | g C m-2 day-1 | 12423000 | 0.476856 | 0.714455 | 0.715468 | 0.716357 | 0.72364 |
| SOAP | SR | daily | g C m-2 day-1 | 517625 | 0.446365 | 0.68911 | 0.722422 | 0.701828 | 0.708154 |
