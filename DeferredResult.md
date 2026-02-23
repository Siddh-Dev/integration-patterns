@RestController
@RequestMapping("/accounts/{accountId}/transactions")
public class InstalmentController {

    @Autowired
    private DownstreamService downstreamService;

    @PostMapping("/{transactionId}/instalments")
    public DeferredResult<ResponseEntity<?>> createInstalment(
            @PathVariable String accountId,
            @PathVariable String transactionId,
            @RequestBody InstalmentRequest request) {

        // 1. Set 2 second timeout
        DeferredResult<ResponseEntity<?>> deferredResult = new DeferredResult<>(2000L);

        // 2. What to return if downstream takes MORE than 2 seconds
        deferredResult.onTimeout(() -> {
            deferredResult.setErrorResult(
                ResponseEntity.status(HttpStatus.ACCEPTED)
                    .body(Map.of(
                        "status", "PROCESSING",
                        "message", "Request accepted, processing in background"
                    ))
            );
        });

        // 3. Fire downstream call in background thread
        CompletableFuture.supplyAsync(() -> downstreamService.callDownstream(request))
            .thenAccept(response -> {
                // 4. If downstream responds within 2s, return actual result
                deferredResult.setResult(
                    ResponseEntity.status(HttpStatus.CREATED).body(response)
                );
            })
            .exceptionally(ex -> {
                deferredResult.setErrorResult(
                    ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                        .body(Map.of("error", ex.getMessage()))
                );
                return null;
            });

        return deferredResult;
    }
}
