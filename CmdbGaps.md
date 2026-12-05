import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow, Tag } from "@carbon/react";
import { Legend, ParetoChart, Series, StackedBars } from "./charts";
import { CMDB_STATUSES, CmdbGaps as CmdbGapsData, CmdbStacked, CmdbStatus } from "./api";
import { formatShare } from "./fsi/api";
import Stat from "./Stat";

// Each status gets a fixed colour, so the same meaning reads the same on every bar: clean is the cool one.
const STATUS_COLORS: Record<CmdbStatus, string> = {
  "No CI recorded": "var(--cog-chart-4)",
  "CI not in CMDB": "var(--cog-chart-2)",
  "CI with a CMDB gap": "var(--cog-chart-3)",
  Clean: "var(--cog-chart-6)",
};

const share = (part: number, total: number) => (total ? formatShare(part / total) : "Not found");

// Stacked bars over one status per incident: every row adds up to its incidents.
function statusSeries(rows: CmdbStacked[]): Series[] {
  return CMDB_STATUSES.map((status) => ({ name: status, values: rows.map((row) => row.statuses[status]) }));
}

// The CMDB gaps seen from the tickets (cog/cmdb_gaps.py). Shown on the Coverage page and the Data quality page.
// Null means no CMDB record is loaded: the section says so, never a set of zeros.
export default function CmdbGaps({ data }: { data: CmdbGapsData | null }) {
  if (!data) {
    return (
      <p>
        Not loaded. CMDB records come from the live ServiceNow API only, for the configuration items the incidents name.
        Switch Data to Live to see the gaps.
      </p>
    );
  }
  if (!data.statuses || !data.by_gap) return <p>The CMDB gaps could not be read: the figures are not in the expected form.</p>;
  if (data.total === 0) return <p>No live incidents to check against the CMDB.</p>;

  const s = data.statuses;
  const withRecord = data.total - s[CMDB_STATUSES[0]];
  const routing = data.by_gap.find((g) => g.gap === "Possible routing mismatch");

  return (
    <>
      <div className="cog-tiles">
        <Stat label="Incidents naming a CI" value={data.total.toLocaleString()}
              detail={`${withRecord.toLocaleString()} name a CI, ${s[CMDB_STATUSES[0]].toLocaleString()} name none. Matched to the CMDB by CI name.`} />
        <Stat label="CI not in the CMDB" value={share(s[CMDB_STATUSES[1]], withRecord)}
              detail={`${s[CMDB_STATUSES[1]].toLocaleString()} incidents name a CI that the last load did not fetch from the CMDB (matched by name). That is not proof the CI is missing from ServiceNow.`} />
        <Stat label="On a CI with a CMDB gap" value={share(s[CMDB_STATUSES[2]], withRecord)}
              detail={`${s[CMDB_STATUSES[2]].toLocaleString()} incidents. A CI can have several gaps, so the gap counts below overlap.`} />
        <Stat label="Possible routing mismatch" value={routing ? routing.incidents.toLocaleString() : "0"}
              detail={`${routing?.cis ?? 0} CIs whose tickets go mostly to another team than the CI's support group. Possible, not proven.`} />
      </div>

      <h3>Incidents by FSI application</h3>
      <StackedBars title="CMDB status by FSI application" keys={data.by_application.map((r) => r.key)}
                   series={statusSeries(data.by_application)} colors={STATUS_COLORS} />
      <Legend series={CMDB_STATUSES.map((name) => ({ name, values: [] }))} colors={STATUS_COLORS} />

      <h3>Incidents by CI class</h3>
      <StackedBars title="CMDB status by CI class" keys={data.by_class.map((r) => r.key)}
                   series={statusSeries(data.by_class)} colors={STATUS_COLORS} />
      <Legend series={CMDB_STATUSES.map((name) => ({ name, values: [] }))} colors={STATUS_COLORS} />

      <h3>Gaps by type</h3>
      <p className="cog-section-note">An incident can have several gaps, so these counts do not add up to the incidents on gaps.</p>
      <Table aria-label="CMDB gaps by type" size="sm">
        <TableHead>
          <TableRow>
            <TableHeader>Gap</TableHeader>
            <TableHeader>Incidents</TableHeader>
            <TableHeader>CIs</TableHeader>
          </TableRow>
        </TableHead>
        <TableBody>
          {data.by_gap.map((g) => (
            <TableRow key={g.gap}>
              <TableCell>{g.gap}</TableCell>
              <TableCell>{g.incidents.toLocaleString()}</TableCell>
              <TableCell>{g.cis.toLocaleString()}</TableCell>
            </TableRow>
          ))}
        </TableBody>
      </Table>

      <h3>Support groups on gapped CIs</h3>
      <StackedBars title="CMDB status by support group" keys={data.by_support_group.map((r) => r.key)}
                   series={statusSeries(data.by_support_group)} colors={STATUS_COLORS} />
      <Legend series={CMDB_STATUSES.map((name) => ({ name, values: [] }))} colors={STATUS_COLORS} />

      <h3>Fix these first</h3>
      {data.worklist.length === 0 ? (
        <p>No CI with a CMDB gap or missing from the CMDB in the live incidents.</p>
      ) : (
        <>
          <ParetoChart title="Incidents by CI on a gap, with the running share" keys={data.pareto.map((p) => p.ci)}
                       counts={data.pareto.map((p) => p.incidents)} running={data.pareto.map((p) => p.running_share)} />
          <Table aria-label="CIs to fix first" size="sm">
            <TableHead>
              <TableRow>
                <TableHeader>Configuration item</TableHeader>
                <TableHeader>Incidents</TableHeader>
                <TableHeader>Gaps</TableHeader>
                <TableHeader>CMDB support group</TableHeader>
                <TableHeader>Main assignment group</TableHeader>
                <TableHeader>FSI application</TableHeader>
              </TableRow>
            </TableHead>
            <TableBody>
              {data.worklist.map((w) => (
                <TableRow key={w.ci}>
                  <TableCell>{w.ci}</TableCell>
                  <TableCell>{w.incidents.toLocaleString()}</TableCell>
                  <TableCell>{w.gaps.map((g) => <Tag key={g} type="gray" size="sm">{g}</Tag>)}</TableCell>
                  <TableCell>{w.support_group ?? "None recorded"}</TableCell>
                  <TableCell>{w.top_group}</TableCell>
                  <TableCell>{w.application}</TableCell>
                </TableRow>
              ))}
            </TableBody>
          </Table>
        </>
      )}
      <p className="cog-section-note">
        Matched by CI name: a renamed or duplicated CI can show as not in the CMDB. Not comparable environments: {data.not_comparable_environment}.
      </p>
    </>
  );
}
