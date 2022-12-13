# CB-Dragonfly 이슈

### MY-Image 기반 VM 모니터링 지원 현황 및 이슈
  <table>
      <thead>
          <tr>
              <th>CSP</th>
              <th>OS</th>
              <th>support (base vm)</th>
              <th>support (new vm)</th>
              <th>not support 원인</th>
          </tr>
      </thead>
      <tbody>
          <tr>
              <td rowspan=2>AWS</td>
              <td>Debian</td>
              <td>X</td>
              <td>X</td>
              <td>
                base vm /etc/hosts 초기화<br />
                new vm /etc/hosts 초기화
              </td>
          </tr>
          <tr>
              <td>Ubuntu</td>
              <td>O</td>
              <td>O</td>
              <td></td>
          </tr>
          <tr>
              <td rowspan=2>Openstack</td>
              <td>Debian</td>
              <td>O</td>
              <td>X</td>
              <td>new vm /etc/hosts 초기화</td>
          </tr>
          <tr>
              <td>Ubuntu</td>
              <td>O</td>
              <td>O</td>
              <td></td>
          </tr>
          <tr>
              <td rowspan=2>Azure</td>
              <td>Debian</td>
              <td>O</td>
              <td>O</td>
              <td></td>
          </tr>
          <tr>
              <td>Ubuntu</td>
              <td>O</td>
              <td>O</td>
              <td></td>
          </tr>
          <tr>
              <td rowspan=2>IBM</td>
              <td>Debian</td>
              <td>O</td>
              <td>O</td>
              <td></td>
          </tr>
          <tr>
              <td>Ubuntu</td>
              <td>O</td>
              <td>O</td>
              <td></td>
          </tr>
          <tr>
              <td rowspan=2>Cloudit</td>
              <td>Debian</td>
              <td>O</td>
              <td>O</td>
              <td></td>
          </tr>
          <tr>
              <td>Ubuntu</td>
              <td>O</td>
              <td>O</td>
              <td></td>
          </tr>
      </tbody>
  </table>