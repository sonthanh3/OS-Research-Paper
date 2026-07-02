# OS-Research-Paper
Repo for OS Research Paper storage. 

**Abstract**

Operating systems rely on virtual memory to run multiple processes when physical RAM is
limited. When memory fills up, the kernel must decide which page to remove, and this decision
is handled by the page replacement algorithm. This paper reviews the four classical algorithms
(FIFO, LRU, CLOCK, and Optimal) with a focus on their tradeoffs rather than their definitions.
The paper then examines how modern research has responded to the weaknesses of these
classical designs. Specifically, it looks at LIRS, CLOCK-Pro, ARC, and recent machine learning
approaches, and discusses what empirical evidence tells us about their real performance. The
evidence shows that classical algorithms remain the foundation of modern research, but that
adaptive and learning-based approaches are pushing the field toward algorithms that can adjust
to workloads on their own.

**I. Introduction**

Modern hardware lets users run many applications at once, but physical RAM is almost never
large enough to hold everything at the same time. To handle this, operating system kernels use
virtual memory. This technique divides each process's data into small units called pages and
moves them between RAM and disk as needed. When a process tries to access a page that is not
currently in RAM, a page fault occurs, and the kernel must bring the page in from disk. If RAM
is already full, another page must be evicted first. Which page gets evicted is decided by the page
replacement algorithm, and because disk access is far slower than RAM, this choice has a large
effect on system performance. This paper does not aim to define these algorithms in detail, but
instead looks at what research tells us about their strengths, weaknesses, and how they are still
evolving today with the help of machine learning [1].

**II. Background: Virtual Memory and Page Fault**

The kernel manages virtual memory using a data structure called the page table, which maps
virtual pages to physical frames. When a page is not found in the table's active mapping, the
CPU triggers a page fault, and the kernel's fault handler decides how to respond. If a free frame
is available, the missing page is simply loaded from disk. If no free frame exists, the kernel must
run a page replacement algorithm to evict an existing page. This eviction step is the focus of the
rest of the paper. Figure 1 illustrates the full sequence of steps the kernel performs to handle a
page fault.

**III. Core Page Replacement Algorithms**

The four classical algorithms have been studied for decades and continue to serve as reference
points in modern research. What makes them worth studying is not their mechanics, which are
well documented in every OS textbook, but the tradeoffs they represent between simplicity,
accuracy, and cost.
FIFO is the simplest of the four. It uses a queue and evicts the oldest loaded page. Its strength is
that it runs in O(1) time with almost no overhead. However, empirical work by Sibai et al. [2]
confirmed that FIFO produces more page faults than LRU across most access patterns, and
demonstrated Belady's anomaly on specific reference strings where adding more memory frames
actually increased the number of page faults. This behavior is one of the main reasons real
production kernels avoid pure FIFO despite its low cost.
LRU improves on FIFO by tracking how recently each page was used, based on the assumption
that recently used pages are likely to be used again. In its pure form, LRU is implemented using
a doubly linked list combined with a hash map, giving O(1) lookup and reordering. Sibai et al.
[2] showed that LRU consistently produces fewer page faults than FIFO across a range of
workloads. The problem is that updating the linked list on every memory access is too expensive
for kernel use. This gap between theoretical performance and practical cost is what motivated
cheaper approximations.
CLOCK is the most widely used of these approximations. Instead of maintaining a fully ordered
list, it arranges pages in a circular structure and uses a single reference bit per page. When
eviction is required, a pointer sweeps through the pages, clearing bits and stopping at the first
page whose bit is already zero. This design captures most of LRU's benefit while keeping the
cost close to FIFO. Its popularity in real kernels shows how much practical implementation cost
matters, not just theoretical fault rates.
Optimal replaces the page that will not be needed for the longest time in the future. Sibai et al.
[2] confirmed that Optimal produces the minimum number of page faults possible for any given
reference string. Since it requires knowledge of future memory accesses, it cannot be
implemented in a real system. Its value lies in being a benchmark. Researchers use it to measure
how close real algorithms come to the theoretical best. Figure 2 illustrates how each algorithm
chooses a page to evict.

**IV. Modern Research Directions**

The classical algorithms handle general workloads reasonably well, but modern applications
expose their weaknesses. Databases, large graph processing, and scientific workloads often
involve access patterns that cause LRU and CLOCK to fail badly. A common example is the
sequential scan: when an application reads through a file larger than RAM, LRU keeps evicting
active pages to make room for one-time reads, a problem often called cache pollution. Modern
research has focused heavily on this and similar problems, producing three main directions.
The first direction targets LRU itself. Jiang and Zhang [3] proposed LIRS, which changes the
signal used for eviction. Instead of tracking how long ago a page was last accessed, LIRS
calculates the inter-reference recency, meaning the distance between two consecutive references
to the same page. Pages with large inter-reference gaps are treated as low priority. This lets LIRS
separate hot pages from one-time reads, which LRU cannot do. Their experiments showed that
LIRS significantly reduced miss ratios on workloads where LRU performed poorly, especially
loops and large sequential scans. LIRS is important because it showed that the assumption
behind LRU, that recency alone predicts future use, does not hold for many real workloads.
The second direction adapts these improvements back into a form the kernel can actually use.
Pure LIRS is expensive because it maintains complex data structures. Jiang, Chen, and Zhang [4]
introduced CLOCK-Pro, which brings the core LIRS idea into the CLOCK framework. It uses
the circular structure and reference bits that make CLOCK cheap, but adds tracking to separate
hot and cold pages. This design is important because it shows that kernel-friendly algorithms do
not need to sacrifice modern research insights. Cost and accuracy can be balanced.

The third direction moves toward algorithms that adapt on their own. Megiddo and Modha [5]
introduced ARC, which maintains two lists at the same time, one for recency and one for
frequency. ARC has a dynamic tuning mechanism that adjusts how much space each list gets
based on which one is causing more page faults. What makes ARC significant is that it removes
the need for manual tuning, which was a long-standing problem in cache and page replacement
research. Systems engineers no longer have to guess whether their workload favors recency or
frequency because the algorithm figures it out.
The most recent work extends this adaptive direction using machine learning. Kim [1] proposed
a Learning-based Page Replacement (LPR) scheme that uses reinforcement learning to choose
between LRU and MRU policies in real time. The model rewards or penalizes each policy based
on past eviction decisions and adjusts its choice as it observes new access patterns. In
experiments on out-of-core graph processing applications, LPR reduced execution time by up to
62 percent compared to existing rule-based adaptive policies. This is important because it shows
that a learning agent can outperform hand-designed rules, and it suggests that future kernel-level
algorithms may look less like static policies and more like small learning systems embedded in
the OS.
Together, these four approaches show how research is moving away from fixed, one-size-fits-all
rules and toward algorithms that can respond to the workload in front of them.

**V. Conclusion**

Page replacement remains one of the most studied problems in OS kernel research, and the
reason is simple. Every improvement in eviction decisions has a direct effect on system
performance. The four classical algorithms studied in this paper are still the foundation on which
modern work is built, but modern research has moved beyond simply defining them. LIRS and
CLOCK-Pro address the weaknesses that LRU and CLOCK show on sequential and looping
workloads. ARC introduces automatic tuning that removes manual guesswork. Learning-based
approaches like LPR go further and let the kernel adjust its own policy in real time. As
workloads continue to grow more diverse and unpredictable, page replacement will remain an
active area of research, and future systems are likely to blend classical structures with adaptive
and learning-based techniques.


**References**

[1] H. Kim, "Learning-based page replacement scheme for efficient I/O processing," Scientific
Reports, vol. 15, art. no. 4721, Feb. 2025.

[2] F. N. Sibai et al., "Development of a virtual memory simulator to analyze the goodness of
page replacement algorithms," in Proc. 4th Int. Conf. Innovations in Information Technology
(IIT), Dubai, UAE, Nov. 2007, pp. 536–540.

[3] S. Jiang and X. Zhang, "LIRS: An efficient low inter-reference recency set replacement
policy to improve buffer cache performance," in Proc. ACM SIGMETRICS Conf.
Measurement and Modeling of Computer Systems, Marina Del Rey, CA, USA, Jun. 2002, pp.
31–42.

[4] S. Jiang, F. Chen, and X. Zhang, "CLOCK-Pro: An effective improvement of the CLOCK
replacement," in Proc. USENIX Annual Technical Conf., Anaheim, CA, USA, Apr. 2005, pp.
323–336.

[5] N. Megiddo and D. S. Modha, "Outperforming LRU with an adaptive replacement cache
algorithm," IEEE Computer, vol. 37, no. 4, pp. 58–65, Apr. 2004.
