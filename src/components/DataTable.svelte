<!-- <div>
  <div class="flex items-center py-4 mb-2">
    <div class="flex gap-2">
      <Input
        placeholder="Filter by name..."
        onChange={(event) => table.getColumn("name")?.setFilterValue(event.target.value)}
        class="max-w-sm"
      />
      <Input
        placeholder="Filter by ports..."
        onChange={(event) => setPortsFilter(event.target.value)}
        class="max-w-sm"
      />
      <Input
        placeholder="Filter by product..."
        onChange={(event) => table.getColumn("product")?.setFilterValue(event.target.value)}
        class="max-w-sm"
      />
      <Button
        variant="outline"
        class="ml-auto"
        onClick={() => {
          table.getColumn("product")?.setFilterValue("");
          setPortsFilter("");
          table.getColumn("name")?.setFilterValue("");
        }}
      >
        Clear
      </Button>
    </div>
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline" class="ml-auto">Columns</Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end">
        <DropdownMenuCheckboxItem class="capitalize">id</DropdownMenuCheckboxItem>
      </DropdownMenuContent>
    </DropdownMenu>
  </div>
  <div class="overflow-hidden rounded-md border mb-4">
    <Table>
      <TableHeader>
        <TableRow>
          <TableHead>test2</TableHead>
        </TableRow>
      </TableHeader>
      <TableBody>
        <TableRow class="cursor-pointer hover:bg-muted/50">
          <TableCell>test1</TableCell>
        </TableRow>
      </TableBody>
    </Table>
  </div>
  <DataTablePagination {table} />
</div> -->
