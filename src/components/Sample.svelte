<script>
  import Button from "$lib/components/ui/button/button.svelte";
  import { Table, Caption, Header, Row, Head, Body, Cell } from "$lib/components/ui/table/index.js";

  let count = $state(0);

  function addCount() {
    count += 1;
  }
</script>

<div class="bg-amber-100 p-4">
  <div class="pt-2 pb-2">
    <h2>This is a sample svelte component</h2>
    <Button onclick={addCount}>Click me</Button>
    <p>Button clicked {count} times.</p>
  </div>
  <div class="pt-2 pb-2">
    <div class="container mx-auto py-10">
      <Table class="bg-gray-50">
        <Caption>A list of your recent invoices.</Caption>
        <Header>
          <Row>
            <Head class="w-[100px]">Invoice</Head>
            <Head>Status</Head>
            <Head>Method</Head>
            <Head class="text-right">Amount</Head>
          </Row>
        </Header>
        <Body>
          <Row>
            <Cell class="font-medium">INV001</Cell>
            <Cell>Paid</Cell>
            <Cell>Credit Card</Cell>
            <Cell class="text-right">$250.00</Cell>
          </Row>
          <Row>
            <Cell class="font-medium">INV001</Cell>
            <Cell>Paid</Cell>
            <Cell>Credit Card</Cell>
            <Cell class="text-right">$250.00</Cell>
          </Row>
          <Row>
            <Cell class="font-medium">INV001</Cell>
            <Cell>Paid</Cell>
            <Cell>Credit Card</Cell>
            <Cell class="text-right">$250.00</Cell>
          </Row>
        </Body>
      </Table>
    </div>
  </div>
</div>
