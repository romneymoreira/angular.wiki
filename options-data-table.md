html....
 <table class="table table-hover table-condensed table-striped" datatable="ng" dt-options="vm.dtOptions" ng-show="vm.beneficiarios.length > 0">
                        <thead>
                            <tr class="bg-complete-lighter">
                                <th style="width:15%">Código</th>
                                <th style="width: 45%;">Nome</th>
                                <th style="width: 18%;">Categoria</th>
                                <th style="text-align: center; width: 27%;"></th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr ng-repeat="item in vm.beneficiarios">
                                <td>{{ item.CodigoUsuario }}</td>
                                <td>{{ item.NomeUsuario }}</td>
                                <td>{{ item.TipoUsuario }}</td>
                                <td style="text-align: center;">
                                    <button class="btn btn-warning btn-xs no-margin" ng-if="item.StatusCarteira == null" ng-click=" vm.adicionar(item)" tooltip="Adicionar"><i class="fa fa-plus"></i></button>
                                    <span class="badge badge-important" ng-if="item.StatusCarteira != null">{{item.StatusCarteira}}</span>
                                </td>
                            </tr>
                        </tbody>
                    </table>

js.....
vm.dtOptions = DTOptionsBuilder.newOptions().withOption('order', [1, 'asc']).withOption('searching', false).withOption('pageLength', 3).withOption('bFilter', false).withOption('bLengthChange', false);
