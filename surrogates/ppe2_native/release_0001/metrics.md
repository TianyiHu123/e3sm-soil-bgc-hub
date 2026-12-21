# Full training and protected final-test metrics

December 21, 2026 standardized evaluation of the unchanged frozen release; end-to-end predicted upstream inputs, parent ELM reference. Scores pool member–time pairs within each site/output/resolution. C/N uses physical member pairs. Training and protected final test are distinct. See the [release report](README.md) for calendar, masks, sample populations and definitions; the [CSV](standardized/training_test_metrics.csv) retains full precision. No undefined scores occur in these populations.

## Actual training: 819 members per site

| Site | Output | Resolution | Units | Valid samples | Predictive R² | RMSE | d_r | KGE (2009) | Pearson r |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| ABBY | TOTSOMC | member | g C m-2 | 819 | 0.989659 | 2816.49 | 0.960822 | 0.971187 | 0.995104 |
| ABBY | TOTSOMN | member | g N m-2 | 819 | 0.98975 | 280.404 | 0.960761 | 0.971772 | 0.995136 |
| ABBY | GPP | hourly | g C m-2 day-1 | 49631400 | 0.968411 | 2.29576 | 0.942717 | 0.97391 | 0.984335 |
| ABBY | GPP | daily | g C m-2 day-1 | 2067975 | 0.981847 | 0.900116 | 0.94553 | 0.977387 | 0.991283 |
| ABBY | SR | hourly | g C m-2 day-1 | 49631400 | 0.954126 | 0.289348 | 0.904949 | 0.974933 | 0.977478 |
| ABBY | SR | daily | g C m-2 day-1 | 2067975 | 0.965822 | 0.245071 | 0.916738 | 0.979265 | 0.983378 |
| JERC | TOTSOMC | member | g C m-2 | 819 | 0.991031 | 2691.26 | 0.963952 | 0.964188 | 0.996022 |
| JERC | TOTSOMN | member | g N m-2 | 819 | 0.990626 | 275.226 | 0.964372 | 0.965827 | 0.995756 |
| JERC | GPP | hourly | g C m-2 day-1 | 49631400 | 0.948324 | 3.3676 | 0.932511 | 0.952882 | 0.973932 |
| JERC | GPP | daily | g C m-2 day-1 | 2067975 | 0.932819 | 1.5792 | 0.895278 | 0.923557 | 0.966794 |
| JERC | SR | hourly | g C m-2 day-1 | 49631400 | 0.934848 | 0.57253 | 0.881624 | 0.951097 | 0.96691 |
| JERC | SR | daily | g C m-2 day-1 | 2067975 | 0.951274 | 0.481971 | 0.896438 | 0.95504 | 0.975451 |
| OSBS | TOTSOMC | member | g C m-2 | 819 | 0.986829 | 3091.99 | 0.961011 | 0.973083 | 0.993596 |
| OSBS | TOTSOMN | member | g N m-2 | 819 | 0.987191 | 304.824 | 0.962456 | 0.973212 | 0.993783 |
| OSBS | GPP | hourly | g C m-2 day-1 | 49631400 | 0.940944 | 3.55265 | 0.928302 | 0.946273 | 0.970149 |
| OSBS | GPP | daily | g C m-2 day-1 | 2067975 | 0.918905 | 1.60166 | 0.876307 | 0.91017 | 0.959634 |
| OSBS | SR | hourly | g C m-2 day-1 | 49631400 | 0.934179 | 0.504925 | 0.883262 | 0.949628 | 0.966597 |
| OSBS | SR | daily | g C m-2 day-1 | 2067975 | 0.949584 | 0.429883 | 0.897222 | 0.952436 | 0.974638 |
| SOAP | TOTSOMC | member | g C m-2 | 819 | 0.981333 | 4576.47 | 0.952049 | 0.938001 | 0.992103 |
| SOAP | TOTSOMN | member | g N m-2 | 819 | 0.983684 | 427.818 | 0.954933 | 0.939583 | 0.993269 |
| SOAP | GPP | hourly | g C m-2 day-1 | 49631400 | 0.960511 | 1.98993 | 0.92834 | 0.962604 | 0.980158 |
| SOAP | GPP | daily | g C m-2 day-1 | 2067975 | 0.966658 | 1.00267 | 0.918019 | 0.961503 | 0.983545 |
| SOAP | SR | hourly | g C m-2 day-1 | 49631400 | 0.898184 | 0.307919 | 0.845196 | 0.938296 | 0.948547 |
| SOAP | SR | daily | g C m-2 day-1 | 2067975 | 0.92192 | 0.259313 | 0.862168 | 0.949905 | 0.960873 |

## Protected final test: 205 members per site

| Site | Output | Resolution | Units | Valid samples | Predictive R² | RMSE | d_r | KGE (2009) | Pearson r |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| ABBY | TOTSOMC | member | g C m-2 | 205 | 0.861014 | 9037.17 | 0.866941 | 0.827051 | 0.933733 |
| ABBY | TOTSOMN | member | g N m-2 | 205 | 0.837797 | 976.544 | 0.865161 | 0.825211 | 0.919764 |
| ABBY | GPP | hourly | g C m-2 day-1 | 12423000 | 0.92266 | 3.53809 | 0.924681 | 0.951806 | 0.961587 |
| ABBY | GPP | daily | g C m-2 day-1 | 517625 | 0.898482 | 2.09933 | 0.909292 | 0.941653 | 0.949654 |
| ABBY | SR | hourly | g C m-2 day-1 | 12423000 | 0.756452 | 0.655459 | 0.832634 | 0.871971 | 0.876055 |
| ABBY | SR | daily | g C m-2 day-1 | 517625 | 0.762018 | 0.636384 | 0.841791 | 0.875044 | 0.879034 |
| JERC | TOTSOMC | member | g C m-2 | 205 | 0.8463 | 10269 | 0.872767 | 0.821597 | 0.924878 |
| JERC | TOTSOMN | member | g N m-2 | 205 | 0.798732 | 1175.97 | 0.866426 | 0.826681 | 0.894973 |
| JERC | GPP | hourly | g C m-2 day-1 | 12423000 | 0.896322 | 4.73134 | 0.91739 | 0.932335 | 0.94723 |
| JERC | GPP | daily | g C m-2 day-1 | 517625 | 0.795314 | 2.72205 | 0.854356 | 0.866231 | 0.893738 |
| JERC | SR | hourly | g C m-2 day-1 | 12423000 | 0.763651 | 1.08626 | 0.829991 | 0.833032 | 0.875773 |
| JERC | SR | daily | g C m-2 day-1 | 517625 | 0.772442 | 1.03901 | 0.842214 | 0.832163 | 0.880746 |
| OSBS | TOTSOMC | member | g C m-2 | 205 | 0.869957 | 8807.48 | 0.879108 | 0.864403 | 0.934566 |
| OSBS | TOTSOMN | member | g N m-2 | 205 | 0.802904 | 1083.8 | 0.864655 | 0.855331 | 0.896165 |
| OSBS | GPP | hourly | g C m-2 day-1 | 12423000 | 0.910858 | 4.3524 | 0.920623 | 0.934383 | 0.954413 |
| OSBS | GPP | daily | g C m-2 day-1 | 517625 | 0.822749 | 2.3124 | 0.84799 | 0.873003 | 0.907252 |
| OSBS | SR | hourly | g C m-2 day-1 | 12423000 | 0.793767 | 0.878744 | 0.841592 | 0.860456 | 0.892209 |
| OSBS | SR | daily | g C m-2 day-1 | 517625 | 0.802761 | 0.836222 | 0.853773 | 0.860203 | 0.897107 |
| SOAP | TOTSOMC | member | g C m-2 | 205 | 0.809403 | 13838.3 | 0.837796 | 0.786647 | 0.907259 |
| SOAP | TOTSOMN | member | g N m-2 | 205 | 0.776233 | 1499.49 | 0.828461 | 0.772378 | 0.887958 |
| SOAP | GPP | hourly | g C m-2 day-1 | 12423000 | 0.918058 | 2.83072 | 0.912129 | 0.952851 | 0.958752 |
| SOAP | GPP | daily | g C m-2 day-1 | 517625 | 0.900756 | 1.69976 | 0.888348 | 0.945477 | 0.950237 |
| SOAP | SR | hourly | g C m-2 day-1 | 12423000 | 0.511092 | 0.679468 | 0.740933 | 0.749567 | 0.75063 |
| SOAP | SR | daily | g C m-2 day-1 | 517625 | 0.508255 | 0.6568 | 0.753486 | 0.748851 | 0.749728 |
